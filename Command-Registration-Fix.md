# 命令注册时机修复

> 本仓库相对上游 Dynmap `v3.6` 的**主要改动**。

---

## 一、现象：日志说注册成功了，命令却用不了

服务器：Minecraft **1.20.1** / Forge **47.4.16** / Java 17。

| 项目 | 状态 |
|---|---|
| Dynmap Web 地图 | ✅ 正常 |
| 方块渲染、增量更新 | ✅ 正常 |
| Postgres 存储 | ✅ 正常 |
| 命令注册日志 | ✅ 打印 `[Dynmap] Register commands` |
| **`/dynmap` 等四个命令** | ❌ **无法执行** |
| `/spark`、原版命令 | ✅ 正常 |

最迷惑的地方：**日志明确说注册成功了，命令却用不了。**

一度怀疑是 KubeJS。但审计其 mixin 源码后可以确认，那些 mixin 只注入 `MinecraftServer` 的 `<init>` / `tickServer` / `reloadResources`，以及给 `CommandSourceStack` 加一个 `kjs$sendSuccess` 重载，**不触碰 `Commands` 与命令派发器**。

---

## 二、根因：注册得太晚了

关键在 Forge 的事件顺序：

```
RegisterCommandsEvent          ← 游戏真正解析命令所用的钩子
    ↓
ServerAboutToStartEvent        ← Dynmap 在这里注册（太晚了）
    ↓
ServerStartedEvent             ← allowLogins 在此之后才置位
```

Forge 1.19+ 的 `Commands` 在**构造时**触发 `RegisterCommandsEvent`。这才是命令注册的正确时机。

而 Dynmap 的 Forge 端写的是 **1.12 时代的老写法**：

```java
// 原版 Dynmap —— 时机错误
@SubscribeEvent
public void onServerStarting(ServerAboutToStartEvent event) {
    server = event.getServer();
    if(plugin == null) plugin = proxy.startServer(server);
    plugin.onStarting(server.getCommands().getDispatcher());   // ← 太晚
}
```

**决定性证据**：整个仓库 grep `RegisterCommandsEvent`，**零命中** —— 这个事件从未被使用过。

节点确实被加进了 dispatcher（所以日志正常打印），但它们没有成为游戏解析命令那棵树的一部分，于是命令无法执行。

---

## 三、修复

### 3.1 在正确的事件里注册

`DynmapMod` 新增处理器：

```java
@SubscribeEvent
public void onRegisterCommands(RegisterCommandsEvent event) {
    CommandDispatcher<CommandSourceStack> cd = event.getDispatcher();
    new DynmapCommand(null).register(cd);
    new DmapCommand(null).register(cd);
    new DmarkerCommand(null).register(cd);
    new DynmapExpCommand(null).register(cd);
    commandsRegistered = true;
    Log.info("Register commands (RegisterCommandsEvent): dynmap=" + (cd.getRoot().getChild("dynmap") != null)
            + " dmap=" + (cd.getRoot().getChild("dmap") != null)
            + " dmarker=" + (cd.getRoot().getChild("dmarker") != null)
            + " dynmapexp=" + (cd.getRoot().getChild("dynmapexp") != null)
            + " rootchildren=" + cd.getRoot().getChildren().size());
}
```

### 3.2 为什么不能简单地"提前创建 plugin"

`RegisterCommandsEvent` 比 `ServerAboutToStartEvent` **更早**触发，那时 `DynmapPlugin` 还不存在。

而创建 plugin 并不只是 `new` 一下 —— `Proxy.startServer()` 会顺带跑一整套初始化：

```java
public DynmapPlugin startServer(MinecraftServer srv) {
    DynmapPlugin plugin = DynmapPlugin.plugin;
    if (plugin == null) {
        plugin = new DynmapPlugin(srv);
        plugin.onEnable();          // 建 core、读配置、广播 DynmapCommonAPI
    }
    return plugin;
}
```

`onEnable()` 里会 `new DynmapCore()`、`core.initConfiguration(null)`、`DynmapCommonAPIListener.apiInitialized(core)` —— 把它提前到 `Commands` 构造期间，会打乱初始化时序，也可能影响其它模组拿到 API 的时机。

**所以不提前创建，改成让命令处理器延迟解析目标：**

```java
private DynmapPlugin plugin() {
    return (plugin != null) ? plugin : DynmapMod.plugin;   // 执行时才解析
}
```

节点提前注册好，真正执行时再去拿已经就绪的 plugin。`DynmapCommandHandler.execute()` 也相应改为接收 `CommandSourceStack` 而不是 `MinecraftServer`。

### 3.3 保留一条受保护的兜底路径

`DynmapPlugin.onStarting()` 不再无条件注册：

```java
if (DynmapMod.commandsRegistered) {
    Log.info("Commands already registered at RegisterCommandsEvent");
    return;
}
```

**两条路径只会走一条。** 原因是 Brigadier 的行为：

```java
// CommandDispatcher.register()
final LiteralCommandNode<S> existing = (LiteralCommandNode<S>) this.root.getChild(command.getLiteral());
if (existing != null) {
    command.getChildren().forEach(child -> {
        if (child instanceof LiteralCommandNode) {
            existing.addChild((LiteralCommandNode<S>) child);
        } else {
            throw new IllegalStateException("Cannot merge argument node ...");   // ← 这里
        }
    });
}
```

Dynmap 的命令子节点是 `argument("args", greedyString())` —— **参数节点**，不是 literal。同一个 literal 注册两次，第二次会直接抛 `IllegalStateException`。

### 3.4 诊断日志

`onServerStarting()` 现在会打印**实际 dispatcher** 里是否还有那四个命令：

```java
CommandDispatcher<CommandSourceStack> live = server.getCommands().getDispatcher();
Log.info("[Dynmap] live dispatcher: dynmap=" + (live.getRoot().getChild("dynmap") != null) + ...);
```

如果这里显示 `dynmap=false`，说明游戏执行的 dispatcher 与注册时用的**不是同一个实例** —— 那才是真正的根因。这条日志就是为了在服务器上一次性判定。

---

## 四、实测验证方法

启动服务器后：

```bash
sudo docker exec MCSM-b2628e grep -E 'Register commands|live dispatcher' /data/logs/latest.log
```

期望看到：

```
[Dynmap] Register commands (RegisterCommandsEvent): dynmap=true dmap=true dmarker=true dynmapexp=true rootchildren=NN
[Dynmap] live dispatcher: dynmap=true dmap=true dmarker=true dynmapexp=true rootchildren=NN
```

然后在游戏内或服务器控制台试 `/dynmap stats`（**控制台不要带前导 `/`**，这是 Minecraft 本身的规则）。

---

## 五、字节码自证

不启动服务器也能确认修复进了 jar：

```bash
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapMod | findstr RegisterCommands
```

```
public static boolean commandsRegistered;
public void onRegisterCommands(net.minecraftforge.event.RegisterCommandsEvent);
```

```bash
javap -c -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapMod | findstr getDispatcher
```

```
   1: invokevirtual  RegisterCommandsEvent.getDispatcher:()Lcom/mojang/brigadier/CommandDispatcher;
   5: new            org/dynmap/forge_1_20/DynmapCommand
  14: invokevirtual  DynmapCommand.register:(Lcom/mojang/brigadier/CommandDispatcher;)V
```

```bash
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapCommandHandler
```

```
  private org.dynmap.forge_1_20.DynmapPlugin plugin();
  public int execute(net.minecraft.commands.CommandSourceStack, java.lang.String);
```

---

## 六、改动清单

| 文件 | 改动 |
|---|---|
| `DynmapMod.java` | 新增 `onRegisterCommands()`、`commandsRegistered` 标志、诊断日志；`onServerStarting()` 增加 dispatcher 检查 |
| `DynmapPlugin.java` | `onStarting()` 加幂等守卫；`DynmapCommandHandler` 改为延迟解析 plugin |
| `settings.gradle` | 收窄为三个项目（见 [构建与部署](Build-and-Deploy)） |

---

## 七、诚实的边界

这个修复在**字节码层面已完整验证**，但**尚未在真实服务器上实测**。

- 支持它的依据：四年未动的注册时机是一个**真实存在的 bug**，且 Forge 1.19+ 的正确做法确实是 `RegisterCommandsEvent`。
- 不确定的部分：`/dynmap` 失效的完整根因无法离线证实。诊断日志会给出判定。

**如果修复不生效**，[渲染 API](Render-API-Patch) 是不依赖命令系统的保底手段。
