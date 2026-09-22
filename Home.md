# Dynmap-KubeJS Wiki

本 Wiki 记录 [Dynmap-KubeJS](https://github.com/Childish-Ghost/dynmap-KubeJS) 这个分支的由来、改动细节与运维方法。

**一句话**：Dynmap 的 Web 地图一切正常，唯独 `/dynmap` 命令无法执行；本分支不去修根因，而是给 Dynmap 内核加了一个**绕开命令系统**的渲染入口。

---

## 页面索引

| 页面 | 内容 |
|---|---|
| **[本次改动：渲染 API 补丁](Render-API-Patch)** | 问题现象、排查事实、四个候选方案的取舍、最终实现与启动时序 |
| **[构建与部署](Build-and-Deploy)** | 环境要求、构建命令、`settings.gradle` 的取舍、替换 jar、验证方法 |
| **[排查记录：DynmapBlockScan 触发看门狗](Startup-Hang-Diagnosis)** | `Invalid modellist patch` 刷屏导致单 tick 超 60 秒、服务器被强杀的处理 |

---

## 速查

**下载**：[Releases](https://github.com/Childish-Ghost/dynmap-KubeJS/releases) 页面的 `Dynmap-3.6-forge-1.20.jar`

**配置**（`dynmap/configuration.txt`）：

```yaml
autorender-radius: 1000
autorender-world: world
autorender-map: flat
```

**兼容性**：

| | 版本 |
|---|---|
| Minecraft | 1.20 / 1.20.1 |
| Forge | 46+（实测 47.4.16） |
| Java | 17 |
| DynmapBlockScan | 3.6-251（无需改动） |

**基线**：上游 [webbukkit/dynmap](https://github.com/webbukkit/dynmap) 标签 `v3.6`（commit `cee25bc518`）
