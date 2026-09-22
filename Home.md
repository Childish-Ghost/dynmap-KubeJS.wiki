# Dynmap-KubeJS Wiki

本 Wiki 记录 [Dynmap-KubeJS](https://github.com/Childish-Ghost/dynmap-KubeJS) 这个分支的由来、改动细节与运维方法。

**一句话**：Dynmap 的 Forge 端把命令注册在了 `ServerAboutToStartEvent`（对 Forge 1.19+ 来说太晚了），导致日志显示注册成功、命令却无法执行；本分支改为在 `RegisterCommandsEvent` 注册，恢复 `/dynmap` 等四个命令的原版用法。

---

## 页面索引

| 页面 | 内容 |
|---|---|
| **[命令注册时机修复](Command-Registration-Fix)** | **主要改动**：现象、根因、修复方案、字节码自证、实测方法 |
| [渲染 API（保底手段）](Render-API-Patch) | 不依赖命令系统的 `apiRunCommand` / `apiAutoRender`，以及一路上的方案取舍 |
| [构建与部署](Build-and-Deploy) | 环境要求、构建命令、仓库为何只留 forge-1.20、替换 jar、验证 |
| [排查记录：DynmapBlockScan 触发看门狗](Startup-Hang-Diagnosis) | `Invalid modellist patch` 刷屏导致单 tick 超 60 秒的处理 |

---

## 速查

**下载**：[Releases](https://github.com/Childish-Ghost/dynmap-KubeJS/releases) 页面的 `Dynmap-3.6-forge-1.20.jar`

**原版用法**（命令已修复，与官方文档完全一致）：

```
/dynmap radiusrender <world> <x> <z> <radius> [<map>]
/dynmap fullrender <world>[:<map>]
/dynmap cancelrender <world>
/dynmap stats
/dmap ...    /dmarker ...    /dynmapexp ...
```

服务器控制台里**不要带前导 `/`**。

**保底配置**（`dynmap/configuration.txt`，不写则不启用自动渲染）：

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

**基线**：上游 [webbukkit/dynmap](https://github.com/webbukkit/dynmap) 标签 `v3.6`（commit `cee25bc518`），只保留 `forge-1.20` 平台。
