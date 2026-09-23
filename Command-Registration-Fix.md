# 命令注册修复

## 问题

Dynmap 的 Forge 端在 `ServerAboutToStartEvent` 注册命令，而正确时机是 `RegisterCommandsEvent`。

关键在于 `/reload` 会**重建 `Commands` 并换掉 dispatcher**。上游只在启动时注册一次，节点随旧 dispatcher 一起被丢弃：

```
20:02:03.735  ServerAboutToStartEvent   → 上游 Dynmap 注册进 dispatcher #1
20:02:09.275  Done (6.841s)!
20:02:09.518  [Rcon: Reloading!]        → /reload，Commands #2 建立，dispatcher #1 被弃用
20:02:09.972  RegisterCommandsEvent     → 本补丁在这里重新注册进 #2 ✅
```

reload 发生在**开服之后、玩家进服之前**，所以所有人拿到的命令树里都没有 `/dynmap`。日志里的 `Register commands` 是真的 —— 只是注册进了一个随后被替换的对象。

**MCSManager 等面板会在开服后自动发一次 `/reload`，因此这个 bug 在这类服务器上必然出现。** 不自动 reload 的服务器不会触发，这也是它没成为广泛报告的 bug 的原因。

完整触发链：

```
WorldLoader.load / MinecraftServer 构造
  └─ ReloadableServerResources.loadResources
       └─ new Commands(...)
            └─ ForgeEventFactory.onCommandRegister(...)   ← RegisterCommandsEvent
────────────────────────────────────────────────────────────────────────────
DedicatedServer.initServer
  └─ ServerLifecycleHooks.handleServerAboutToStart(...)
       └─ ServerAboutToStartEvent        ← 上游在这里注册（只此一次）
────────────────────────────────────────────────────────────────────────────
/reload  →  新的 ReloadableServerResources  →  new Commands(...)
                                              ↑ dispatcher 被替换，上游的注册丢失
```

## 变动位置

相对上游 `v3.6`，只改 **2 个文件**：

```
forge-1.20/src/main/java/org/dynmap/forge_1_20/DynmapMod.java
forge-1.20/src/main/java/org/dynmap/forge_1_20/DynmapPlugin.java
```

| # | 文件 | 行 | 位置 | 类型 |
|---|---|---|---|---|
| ① | `DynmapMod.java` | **11–14** | import 区 | 新增 3 个 import |
| ② | `DynmapMod.java` | **119–143** | 类体，`onServerStarting()` 之前 | 新增 `commandsRegistered` 字段 + `onRegisterCommands()` 方法 |
| ③ | `DynmapMod.java` | **152–160** | `onServerStarting()` 内 | 新增诊断日志 |
| ④ | `DynmapPlugin.java` | **1521–1530** | `onStarting()` 内 | 新增幂等守卫 |
| ⑤ | `DynmapPlugin.java` | **2003–2008** | `class DynmapCommandHandler` | 新增 `plugin()` 延迟解析 |
| ⑥ | `DynmapPlugin.java` | **2013–2014** | `register()` 内 | 改：lambda 不再提前取 plugin |
| ⑦ | `DynmapPlugin.java` | **2018–2027** | `execute()` | 改：方法签名 |

`DynmapMod.java` 共 175 行，`DynmapPlugin.java` 共 2055 行。合计 +67 / −7。

---

## 逐处说明

### ① `DynmapMod.java` 11–14 · 新增 import

```diff
+import com.mojang.brigadier.CommandDispatcher;
+import net.minecraft.commands.CommandSourceStack;
 import net.minecraft.server.MinecraftServer;
+import net.minecraftforge.event.RegisterCommandsEvent;
```

### ② `DynmapMod.java` 119–143 · 新增注册入口

```java
public static boolean commandsRegistered = false;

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

四个命令类构造时传 `null` —— plugin 还不存在，靠 ⑤ 的延迟解析在执行时补上。

该事件**每次 `Commands` 重建都会触发**，所以 `/reload` 之后会自动重新注册。

### ③ `DynmapMod.java` 152–160 · 诊断日志

在原有的 `onServerStarting()` 末尾追加，用来确认节点没有丢失：

```java
CommandDispatcher<CommandSourceStack> live = server.getCommands().getDispatcher();
Log.info("[Dynmap] live dispatcher: dynmap=" + (live.getRoot().getChild("dynmap") != null)
        + " dmap=" + (live.getRoot().getChild("dmap") != null)
        + " dmarker=" + (live.getRoot().getChild("dmarker") != null)
        + " dynmapexp=" + (live.getRoot().getChild("dynmapexp") != null)
        + " rootchildren=" + live.getRoot().getChildren().size());
```

### ④ `DynmapPlugin.java` 1521–1530 · `onStarting()` 幂等守卫

```java
public void onStarting(CommandDispatcher<CommandSourceStack> cd) {
    if (DynmapMod.commandsRegistered) {
        Log.info("Commands already registered at RegisterCommandsEvent");
        return;
    }
    Log.warning("RegisterCommandsEvent did not fire - registering commands as fallback");
    // ...原有注册逻辑保留，仅作兜底
}
```

同一个 literal 注册两次时，Brigadier 会尝试合并子节点，而 Dynmap 的子节点是**参数节点**（`argument("args", greedyString())`），会抛 `IllegalStateException`。所以两条路径只能走一条。

### ⑤ `DynmapPlugin.java` 2003–2008 · `DynmapCommandHandler` 延迟解析

```java
private DynmapPlugin plugin() {
    return (plugin != null) ? plugin : DynmapMod.plugin;
}
```

`RegisterCommandsEvent` 早于 `DynmapPlugin` 创建（后者在 `ServerAboutToStartEvent`，创建时还会跑 `onEnable()` 建 core、读配置、广播 API）。所以不提前创建 plugin，改为执行时解析。

### ⑥ `DynmapPlugin.java` 2013–2014 · `register()` 内两行

```diff
-            executes((ctx) -> this.execute(plugin.getMCServer(), ctx.getSource(), ctx.getInput()))).
-            executes((ctx) -> this.execute(plugin.getMCServer(), ctx.getSource(), ctx.getInput())));
+            executes((ctx) -> this.execute(ctx.getSource(), ctx.getInput()))).
+            executes((ctx) -> this.execute(ctx.getSource(), ctx.getInput())));
```

原来在**注册时**就取 `plugin.getMCServer()`，plugin 为 `null` 会直接空指针 —— 这也是必须改的原因之一。

### ⑦ `DynmapPlugin.java` 2018–2027 · `execute()` 改签名

```diff
-    public int execute(MinecraftServer server, CommandSourceStack commandSourceStack,
-        String cmdline) {
+    public int execute(CommandSourceStack commandSourceStack, String cmdline) {
+        DynmapPlugin p = plugin();
+        if (p == null) {
+            Log.warning("'" + cmd + "' used before Dynmap finished starting up");
+            return 0;
+        }
         String[] args = cmdline.split("\\s+");
-        plugin.onCommand(commandSourceStack, cmd, Arrays.copyOfRange(args, 1, args.length));
+        p.onCommand(commandSourceStack, cmd, Arrays.copyOfRange(args, 1, args.length));
         return 1;
     }
```

`DynmapCommandHandler` 是包级类，改签名不影响外部调用者。补丁没有改动任何**公开 API**，`DynmapBlockScan` 保持二进制兼容。

---

## 验证

### 实测日志（Minecraft 1.20.1 / Forge 47.4.16）

```
20:01:33.878  Register commands (RegisterCommandsEvent): dynmap=true dmap=true dmarker=true dynmapexp=true rootchildren=210
20:02:02.197  Starting minecraft server version 1.20.1
20:02:03.735  Commands already registered at RegisterCommandsEvent      ← 幂等守卫生效
20:02:03.737  [Dynmap] live dispatcher: dynmap=true dmap=true dmarker=true dynmapexp=true rootchildren=224
20:02:09.275  Done (6.841s)!
20:02:09.518  [Rcon: Reloading!]
20:02:09.972  Register commands (RegisterCommandsEvent): dynmap=true dmap=true dmarker=true dynmapexp=true rootchildren=210
```

命令执行（控制台，`dynmap stats`）：

```
Tile Render Statistics:
  world.ct:   processed=174,  rendered=174, updated=0, transparent=0
  world.flat: processed=169,  rendered=169, updated=0, transparent=0
  world.t:    processed=1483, rendered=1483, updated=0, transparent=0
  TOTALS:     processed=1826, rendered=1826, updated=0, transparent=0
  Cache hit rate: 92.72%
```

### 产物自证（不启动服务器）

```bash
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapMod | findstr RegisterCommands
```

```
public static boolean commandsRegistered;
public void onRegisterCommands(net.minecraftforge.event.RegisterCommandsEvent);
```
