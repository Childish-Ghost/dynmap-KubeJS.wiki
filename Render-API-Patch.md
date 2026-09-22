# 渲染 API 补丁（保底手段）

> ⚠️ **本页记录的是最初的绕行方案。** 命令失效的根因后来已查明并修复 —— 见 **[命令注册时机修复](Command-Registration-Fix)**。
>
> 渲染 API 作为**不依赖命令系统的保底手段**保留下来。本页也完整保留了这一路的排查过程与方案取舍。

---

## 一、问题：功能好的，命令是坏的

服务器环境：Minecraft **1.20.1** / Forge **47.4.16** / Java 17 / Dynmap 3.6-899。

| 项目 | 状态 |
|---|---|
| Dynmap Web 地图 | ✅ 正常（`http://10.1.0.2:8123`） |
| 方块渲染、增量更新 | ✅ 正常（`tiles` 表持续增长） |
| Postgres 存储 | ✅ 7 张表全部就绪 |
| 命令注册 | ✅ 日志打印 `[Dynmap] Register commands` |
| **`/dynmap` 手动触发渲染** | ❌ **无法执行** |
| `/spark`、原版命令 | ✅ 正常 |

也就是说：**Dynmap 本身工作正常，只是没法用命令主动触发全图/半径渲染。**

想渲染一片区域，原本应该敲：

```
/dynmap radiusrender world 0 0 1000 flat
```

结果这个命令根本无法执行。

---

## 二、排查中确立的事实

### 2.1 Forge 生命周期顺序

```
RegisterCommandsEvent  →  ServerAboutToStartEvent  →  ServerStartedEvent
```

且 `allowLogins` 是在 `ServerStartedEvent` **之后**才置位的（见 `ServerLifecycleHooks.java`）。这个顺序决定了补丁必须挂在 `ServerStartedEvent` 之后，而不能更早。

### 2.2 KubeJS 是被冤枉的（大概率）

社区有说法指向 KubeJS。但直接读 KubeJS `2001` 分支源码后：

- mixin 是**静态声明**的（`common/src/main/resources/kubejs-common.mixins.json`），**没有运行时/脚本注入机制**；
- mixin 目标**只覆盖 Minecraft 与 KubeJS 自己的类**，从不注入第三方模组；
- `MinecraftServerMixin` 只注入 `<init>`、`tickServer`、`reloadResources`；
- `CommandSourceStackMixin` 只是增加了一个 `kjs$sendSuccess` 重载。

**没有一处触碰 `Commands` 或命令派发器。**

> ⚠️ **结论：`/dynmap` 失效的根因至今未被证实。** KubeJS 是嫌疑人，但证据不足以下定论。也可能是 Forge 47.x 与 Dynmap 3.6 的兼容性问题、或其他模组干扰。
>
> 本分支的策略是：**既然根因查不明，就绕开它。**

### 2.3 一个容易混淆的干扰项

排查期间服务器曾被 `ServerHangWatchdog` 强杀。原因是 DynmapBlockScan 扫描时 `Invalid modellist patch` 刷了 45 万行，导致单 tick 超 60 秒。这**与命令问题无关**，详见 [排查记录：DynmapBlockScan 触发看门狗](Startup-Hang-Diagnosis)。

---

## 三、方案取舍

Dynmap 的渲染入口 `MapManager.renderWorldRadius(...)` 和 `renderFullWorld(...)` 是**包级私有**（`void`，无修饰符），外部无法调用。围绕这一点试过四条路：

### 方案甲：改 `MapManager`

把这两个方法改成 `public`，再补 3 处 `sender` 判空。

- ✅ 直接
- ❌ 要动**核心类**
- ❌ 改签名，存在影响 `DynmapBlockScan` 二进制兼容的风险

### 方案乙：走 `core.processCommand`

不碰渲染代码，直接把命令字符串喂给 Dynmap 内核自己的命令处理器——等价于控制台敲 `/dynmap`，但**不经过 Minecraft 的命令派发器**。

`DynmapCore.processCommand(DynmapCommandSender, String, String, String[])` 是 `public` 的。问题只剩下：**怎么造一个 `DynmapCommandSender`？**

三个子变体：

| 变体 | sender 怎么造 | 桥梁放哪 | 结论 |
|---|---|---|---|
| 乙1 | `new ForgeCommandSender(server.createCommandSourceStack())` | 独立类 | ❌ `createCommandSourceStack` 的可见性离线无法证实 |
| **乙2** | `new ForgeCommandSender(){...}` 匿名子类 | **`DynmapPlugin` 内部** | ✅ **采用** |
| 乙3 | 反射调 `MapManager.renderWorldRadius` | 任意 | ❌ 强耦合内部实现，`setAccessible` 脆弱 |

### 方案丙：换 BlueMap

- ❌ BlueMap 构建需要 **Java 21**，服务器跑 Java 17（实测 `UnsupportedClassVersionError: class file version 65.0, up to 61.0`）
- ❌ `BluemapCreateEntityAddon` 要求 BlueMap ≥ 5.7

### 方案丁：靠 KubeJS

- ❌ KubeJS 不支持运行时 mixin 注入
- ❌ KubeJS 脚本反射也调不到包级私有的 `renderWorldRadius`
- ❌ 编辑 `run.sh`、`-Xbootclasspath/a:`、`-Djava.class.path` 均无效（Dynmap 只用 `Class.forName` 扫 JVM classpath）

### 方案对比总表

| | 方案甲 | **方案乙2（采用）** |
|---|---|---|
| 改动位置 | `MapManager` + 改可见性 + 3 处判空 | `DynmapPlugin` 新增 2 方法 + `DynmapMod` 1 行 |
| 触碰核心类 | 是 | **否** |
| 需要 AccessTransformer | 否 | 否 |
| 需要 `createCommandSourceStack` | 否 | 否 |
| 需要 KubeJS 参与 | 否 | **否** |
| 与 DynmapBlockScan 兼容 | 签名变更，有风险 | **零风险（无签名变更）** |
| sender 为 null | 打补丁绕开 | 匿名子类顶替，永不空指针 |

---

## 四、最终实现

### 4.1 为什么匿名子类是安全的

Dynmap 的渲染路径里有若干处会**无条件**调用 `sender.sendMessage(...)`。如果传 `null`，直接空指针。

但 `ForgeCommandSender` 有两个特性恰好可用：

```java
// DynmapPlugin.java —— 非静态内部类
public class ForgeCommandSender implements DynmapCommandSender {
    protected ForgeCommandSender() { sender = null; }        // 无参构造：内部 sender 留 null
    public void sendMessage(String msg) { if(sender != null) {...} }   // 自身是空安全的
}
```

因为它是 `DynmapPlugin` 的**内部类**，而我们的桥梁代码也写在 `DynmapPlugin` 里，所以：

- `protected` 构造函数的可见性天然满足（同类内部）
- 匿名子类只需覆写 `sendMessage`，把它导向日志

于是：

```java
DynmapCommandSender dsender = new ForgeCommandSender() {
    @Override public void sendMessage(String msg) { Log.info("[api] " + msg); }
};
return core.processCommand(dsender, "dynmap", cmd, args);
```

**非空、永不空指针、且完全不需要改动 `MapManager`。**

### 4.2 新增的两个方法

#### `DynmapPlugin.apiRunCommand(String cmdline)`

```java
public boolean apiRunCommand(String cmdline)
```

等价于控制台敲 `/dynmap <cmdline>`，但绕开命令派发器。

- `core` 为 null → 返回 false 并记日志
- `cmdline` 为空 → 返回 false 并记日志
- 内部 `try/catch Throwable`，**任何异常都不会把服务器带崩**

#### `DynmapPlugin.apiAutoRender()`

读配置，在启动完成后自动触发一次半径渲染：

```java
int radius = core.configuration.getInteger("autorender-radius", 0);
if (radius <= 0) { /* 不启用 */ return; }
String world = core.configuration.getString("autorender-world", "world");
String map   = core.configuration.getString("autorender-map", "flat");
apiRunCommand("radiusrender " + world + " 0 0 " + radius + " " + map);
```

同样整体 `try/catch`。

### 4.3 启动时序（已逐步验证）

```
DynmapMod.onServerStarted
  └─ plugin.serverStarted()
       └─ this.onStart()
            └─ core.enableCore(null)
                 └─ initConfiguration(null)
                      └─ configuration = new ConfigurationNode(f)     ← 配置在此就绪
  └─ plugin.apiAutoRender()      ← 此刻 core 与 configuration 必定非 null
```

调用点放在 `plugin.serverStarted()` **之后**，正是为了保证 `core.configuration` 已经加载。

### 4.4 改动清单

| 文件 | 改动 |
|---|---|
| `forge-1.20/.../DynmapPlugin.java` | 在 `onStarting()` 之后插入 `apiRunCommand()` 与 `apiAutoRender()`（+69 行） |
| `forge-1.20/.../DynmapMod.java` | `onServerStarted()` 中加一行 `plugin.apiAutoRender();`（+1 行） |

---

## 五、构建后的字节码自证

补丁是否真的进了 jar，可以反汇编确认，不必相信构建日志：

```bash
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapPlugin | findstr api
```

```
public boolean apiRunCommand(java.lang.String);
public void apiAutoRender();
```

```bash
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar "org.dynmap.forge_1_20.DynmapPlugin$1"
```

```
class org.dynmap.forge_1_20.DynmapPlugin$1 extends org.dynmap.forge_1_20.DynmapPlugin$ForgeCommandSender {
  public void sendMessage(java.lang.String);
}
```

```bash
javap -c -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapMod | findstr apiAutoRender
```

```
invokevirtual #242   // Method org/dynmap/forge_1_20/DynmapPlugin.apiAutoRender:()V
```

三条都对上，说明：匿名子类生成了、方法存在、且**调用真的接上了**。

---

## 六、接口一览

| 方法 | 签名 | 用途 |
|---|---|---|
| `apiRunCommand` | `public boolean apiRunCommand(String cmdline)` | 执行任意 `/dynmap` 子命令（不含前导 `/` 与 `dynmap`） |
| `apiAutoRender` | `public void apiAutoRender()` | 按配置在启动时自动渲染 |

`DynmapMod.plugin` 是 `public static DynmapPlugin plugin;`，因此任何模组（包括 KubeJS）都能反射调用：

```java
DynmapMod.plugin.apiRunCommand("radiusrender world 0 0 1000 flat");
```

**但默认路径完全不需要 KubeJS** —— 服务器启动时自动渲染。

---

## 七、限制与代价

1. **`/dynmap` 依然是坏的。** 本补丁绕开它，没有修它。
2. **根因仍未证实。** 不能据此断定是 KubeJS 的问题。
3. **渲染中心固定 `0 0`。** 要改需编辑 `apiAutoRender()`。
4. **升级需重新打补丁。** 跟随上游新版本时要重新应用这两处改动。
5. **每次构建版本号是 `3.6-Dev`**，除非设置 `BUILD_NUMBER` 环境变量。
6. 构建目标是 Forge `1.20-46.0.1`（与上游官方 jar 相同），运行在 47.4.16 / 1.20.1 上。
