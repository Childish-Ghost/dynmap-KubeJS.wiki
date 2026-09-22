# 命令注册修复

## 问题

Dynmap 的 Forge 端在 `ServerAboutToStartEvent` 注册命令：

```java
@SubscribeEvent
public void onServerStarting(ServerAboutToStartEvent event) {
    plugin.onStarting(server.getCommands().getDispatcher());
}
```

Forge 1.19+ 的 `Commands` 在构造时触发 `RegisterCommandsEvent`，那才是游戏解析命令所用的钩子。在它之后塞节点，节点虽然进了 dispatcher（所以日志打印 `Register commands`），但没有进入游戏解析命令的那棵树，命令无法执行。

事件顺序：

```
RegisterCommandsEvent          ← 正确的注册点
    ↓
ServerAboutToStartEvent        ← 原版在这里注册（太晚）
    ↓
ServerStartedEvent
```

## 实现

### 1. 在正确的事件注册

`DynmapMod`：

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

### 2. 命令处理器延迟解析 plugin

`RegisterCommandsEvent` 早于 `DynmapPlugin` 的创建 —— 后者在 `ServerAboutToStartEvent`，创建时还会跑 `onEnable()` 建 core、读配置、广播 API。因此不提前创建 plugin，改为执行时解析：

```java
private DynmapPlugin plugin() {
    return (plugin != null) ? plugin : DynmapMod.plugin;
}
```

`DynmapCommandHandler.execute()` 相应改为接收 `CommandSourceStack`。

### 3. 幂等守卫

同一个 literal 注册两次时，Brigadier 会尝试合并子节点，而 Dynmap 的子节点是**参数节点**（`argument("args", greedyString())`），会抛 `IllegalStateException`。因此 `onStarting()` 保留兜底路径但加守卫：

```java
if (DynmapMod.commandsRegistered) {
    Log.info("Commands already registered at RegisterCommandsEvent");
    return;
}
```

### 4. 诊断日志

`onServerStarting()` 打印实际 dispatcher 中是否还有那四个命令：

```
[Dynmap] live dispatcher: dynmap=true dmap=true dmarker=true dynmapexp=true rootchildren=NN
```

## 改动文件

| 文件 | 改动 |
|---|---|
| `DynmapMod.java` | 新增 `onRegisterCommands()` 与 `commandsRegistered` 标志 |
| `DynmapPlugin.java` | `onStarting()` 幂等守卫；`DynmapCommandHandler` 延迟解析 plugin |

不改变任何方法签名，`DynmapBlockScan` 保持二进制兼容。
