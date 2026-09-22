# 排查记录：DynmapBlockScan 触发看门狗

> 这是排查 `/dynmap` 命令问题时遇到的**干扰项**。它与命令问题**无关**，但极易被误判为「模组冲突导致服务器起不来」。

---

## 一、现象

服务器启动过程中被强制终止，日志：

```
[Server thread/WARN] [minecraft/MinecraftServer]: Can't keep up! Is the server overloaded?
[Server thread/ERROR] [minecraft/MinecraftServer]: ServerHangWatchdog detected that a single server tick took 60.00 seconds
```

伴随**海量**刷屏：

```
[Dynmap] Invalid modellist patch ...
```

统计：`latest.log` 中此类 `Invalid modellist patch` 达 **455,240 行**。

表面上非常像「Dynmap 与某些模组冲突，把服务器搞崩了」。

---

## 二、真正的原因

**不是冲突，是时间预算。**

- DynmapBlockScan 扫描模组方块时，对每个无法解析的模型输出一行 `Invalid modellist patch`
- 45 万行日志写入 + 扫描本身，全部挤在**同一个 tick** 内完成
- 单 tick 耗时突破 `max-tick-time` 阈值 → 看门狗判定服务器卡死 → 强杀

`server.properties` 原值：

```properties
max-tick-time=60000
```

即 **60 秒**。扫描耗时远超此值。

---

## 三、处理

### 3.1 放宽看门狗（已生效）

```properties
max-tick-time=1800000
```

（30 分钟。也可以设 `-1` 完全禁用看门狗。）

### 3.2 结果

修改后：

| 指标 | 结果 |
|---|---|
| 启动完成 | `Done (6.585s)!` |
| Web 服务器 | `[Dynmap] Web server started on address 0.0.0.0:8123` |
| `ServerHangWatchdog` 出现次数 | **0** |

**这证明问题从来不是模组冲突。**

---

## 四、顺带发现的模型解析缺口

同一份日志里，除 `Invalid modellist patch` 外还有两类真实缺口：

### 4.1 `Failed to open blockstate` — 共 75 处

| 模组 | 数量 |
|---|---|
| createdelight | 53 |
| amendments | 18 |
| createaddition | 1 |
| ldlib | 1 |
| mbd2 | 1 |
| cosmopolitan | 1 |

### 4.2 `Failed to open model` — 共 28 处

| 模组 | 数量 |
|---|---|
| minecraft | 6 |
| extendedae_plus | 5 |
| festival_delicacies | 5 |
| ae2 | 4 |
| trashcans | 4 |
| youkaishomecoming | 2 |
| collectorsreap | 2 |

### 4.3 影响

这些方块在 Dynmap 的 3D 渲染中会**缺模型或显示不正确**，但：

- ✅ 不影响服务器启动
- ✅ 不影响 Web 地图可用性
- ✅ 与 `/dynmap` 命令问题无关

属于模组资源包与 Dynmap 模型库的正常缺口，通常只能等上游或模组作者补齐。

---

## 五、可选的清理

如果日志噪音难以忍受，可以清理 `dynmap/modellist` 里的无效 `patch` 行。

**务必先 dry-run**，确认要删的行再实际执行——误删会让更多方块丢失模型。

相关脚本思路：

1. 解析 `Invalid modellist patch` 行，提取出有问题的条目
2. 与 `modellist` 中的 `patch` 行做匹配
3. 输出**将被删除**的清单供人工确认
4. 确认无误后再执行删除

---

## 六、结论

| 问题 | 结论 |
|---|---|
| 服务器被看门狗强杀 | **扫描耗时 vs tick 预算**，不是模组冲突 |
| 解决方式 | `max-tick-time=1800000` |
| 与 `/dynmap` 命令失败的关系 | **无关** |

排查命令问题时，请先把这件事从嫌疑人名单里划掉。
