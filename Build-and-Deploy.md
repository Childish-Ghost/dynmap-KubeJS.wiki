# 构建与部署

---

## 一、环境要求

| 项目 | 版本 | 说明 |
|---|---|---|
| **JDK** | **17** | 必须是 17。JDK 21 会因 Gradle 7.4.2 不支持而失败 |
| Gradle | 7.4.2 | wrapper 自动下载，无需手装 |
| ForgeGradle | 5.1.+ | 由 `forge-1.20/build.gradle` 声明 |
| 磁盘 | ~5–10 GB | `.gradle` 缓存 + MC 依赖 |
| 网络 | 需可达 Maven / Forge / Mojang | 见下方「Windows TLS 陷阱」 |

### 检查 JDK

```bat
"C:\Program Files\Java\jdk-17\bin\java.exe" -version
```

应输出 `java version "17.0.12"` 之类。

---

## 二、构建

### 命令

**cmd：**

```bat
set JAVA_HOME=C:\Program Files\Java\jdk-17
gradlew.bat :forge-1.20:build --no-daemon
```

**PowerShell：**

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-17'
.\gradlew.bat :forge-1.20:build --no-daemon
```

### 产物

```
target/Dynmap-3.6-forge-1.20.jar
```

同时会产出 `DynmapCore-3.6.jar`、`DynmapCoreAPI-3.6.jar`，以及 `.MD5` 校验文件。

### 耗时

| 场景 | 耗时 |
|---|---|
| 首次（要下 Gradle 发行版 + ForgeGradle + MC 1.20 依赖） | 约 **10 分钟** |
| 之后（依赖已缓存） | 约 **1 分钟** |

### 构建阶段一览

```
:DynmapCoreAPI:compileJava → :jar
:DynmapCore:compileJava → :processResources → :shadowJar
:forge-1.20:compileJava → :processResources → :deobfJar → :jar
:forge-1.20:downloadMcpConfig → :extractSrg → :createMcpToSrg
:forge-1.20:reobfJar → :jarJar(SKIPPED) → :shadowJar → :reobfShadowJar
:forge-1.20:assemble → :build
```

---

## 三、⚠️ `settings.gradle` 的取舍

### 问题

上游 `settings.gradle` 声明了 **40+ 个子项目**：

```
spigot, bukkit-helper-*(13个), fabric-1.{14.4 … 1.20}(17个), forge-1.{14.4 … 1.20}(8个)
```

Gradle 默认会**无条件配置全部子项目**——即使你只想构建 `:forge-1.20`。每个 Fabric 模块都会通过 Loom 去下载对应版本的 Minecraft，合计**十几 GB**，而且极慢。

### 实际依赖

`:forge-1.20:build` 真正需要的只有三个项目：

```
:forge-1.20  →  :DynmapCore  →  :DynmapCoreAPI
```

依据 `forge-1.20/build.gradle`：

```groovy
dependencies {
    implementation project(path: ":DynmapCore", configuration: "shadow")
    implementation project(path: ':DynmapCoreAPI')
    minecraft 'net.minecraftforge:forge:1.20-46.0.1'
}
```

### 本分支的做法

把其余 **35 个平台模块从仓库直接删除**，`settings.gradle` 只保留这三个项目。

> 实操教训：仅仅"从 `settings.gradle` 移除"是不够的。被移除模块的目录仍留在仓库里，而那些目录中未跟踪的构建产物（例如 Loom 的 `build/loom-cache/` 里近千个 jar）会被 `git add -A` 一并提交进去。本仓库第一版精简提交就这样误加了 945 个文件，已重做。
>
> 因此本仓库的 `.gitignore` 增加了 `build/` 规则，防止任何模块的构建产物再次被提交。

**恢复完整多平台源码：**

```bash
git remote add upstream https://github.com/webbukkit/dynmap.git
git fetch upstream --tags
git checkout v3.6
```

代价是重新面对上面那个多版本下载问题。

---

## 四、Windows TLS 陷阱（很坑，单独说）

在部分 Windows 环境下，`curl` / PowerShell 访问 HTTPS 会全部失败：

```
curl: (35) schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS (0x8009030e)
基础连接已经关闭: 接收时发生错误
```

**这不是没网。** 判据：

```bat
curl -sS -o NUL -w "HTTP %{http_code}\n" --max-time 12 http://repo1.maven.org/maven2/
```

如果这条 **HTTP 返回 301**，说明 DNS、TCP、HTTP 全通——挂掉的只是 **schannel 这条 TLS 栈**（`SEC_E_NO_CREDENTIALS` 是客户端凭证获取失败，与网络无关）。

**而 Gradle 用 Java 的 JSSE，不走 schannel，所以不受影响。**

验证 Java 侧 TLS 是否正常（JDK 11+ 支持单文件源码直接运行）：

```java
// NetTest.java
import java.net.HttpURLConnection;
import java.net.URL;

public class NetTest {
    public static void main(String[] a) {
        String[] urls = {
            "https://services.gradle.org/distributions/gradle-7.4.2-bin.zip",
            "https://repo1.maven.org/maven2/",
            "https://maven.minecraftforge.net/",
            "https://libraries.minecraft.net/"
        };
        for (String u : urls) {
            try {
                HttpURLConnection c = (HttpURLConnection) new URL(u).openConnection();
                c.setConnectTimeout(20000);
                c.setReadTimeout(20000);
                c.setInstanceFollowRedirects(false);
                c.setRequestMethod("HEAD");
                System.out.println("OK   " + c.getResponseCode() + "  " + u);
            } catch (Exception e) {
                System.out.println("FAIL " + e + "  " + u);
            }
        }
    }
}
```

```bat
java NetTest.java
```

预期全部 `OK`（`307` / `200` / `200` / `404`，`404` 是 HEAD 打根路径的正常结果）。

### 如果某些域名解析到 `198.18.x.x`

这是 Clash 之类代理的 **fake-ip 模式**（RFC2544 保留段）。若代理开了 TUN，fake-ip 会被透明路由，Java **直连即可**，不需要额外配代理：

```powershell
# 仅在直连失败时才需要
$env:GRADLE_OPTS = '-Dhttps.proxyHost=127.0.0.1 -Dhttps.proxyPort=7890'
```

### 另一个坑：`settings.gradle` 的 BOM

用 PowerShell 的 `Set-Content -Encoding UTF8` 写 `settings.gradle`（Windows PowerShell 5.1）会**带上 BOM**，Groovy 解析器直接报：

```
settings file 'settings.gradle': 1: Unexpected character: '?' @ line 1, column 1.
   ?pluginManagement {
```

**无 BOM 写法：**

```powershell
$enc = New-Object System.Text.UTF8Encoding($false)
[System.IO.File]::WriteAllText('settings.gradle', $content, $enc)
```

---

## 五、部署到服务器

以 MCSManager 容器 `MCSM-b2628e`（宿主机 `Childish-Ghost`）为例。注意 `docker` 需要 `sudo`。

```bash
# 1) 备份原版
sudo docker exec MCSM-b2628e cp \
  "/data/mods/[Olimap]Dynmap-3.6-forge-1.20.jar" \
  "/data/mods/[Olimap]Dynmap-3.6-forge-1.20.jar.bak"

# 2) 把新 jar 传到宿主机（如 /tmp/），再放进容器
#    文件名含方括号，整段务必加引号
sudo docker cp /tmp/Dynmap-3.6-forge-1.20.jar \
  'MCSM-b2628e:/data/mods/[Olimap]Dynmap-3.6-forge-1.20.jar'
```

### 配置

`/data/dynmap/configuration.txt` 追加：

```yaml
# Dynmap-KubeJS API patch
autorender-radius: 1000
autorender-world: world
autorender-map: flat
```

```bash
sudo docker exec MCSM-b2628e sh -c 'cat >> /data/dynmap/configuration.txt <<EOF

# Dynmap-KubeJS API patch
autorender-radius: 1000
autorender-world: world
autorender-map: flat
EOF'
```

- `autorender-radius` ≤ 0 或缺失 → 自动渲染**不启用**（启动日志会说明）
- `autorender-world` 默认 `world`
- `autorender-map` 默认 `flat`

### DynmapBlockScan 不用动

补丁**没有改动任何方法签名**，因此 `[Olimap]DynmapBlockScan-3.6-forge-1.20.jar` 保持原样即可。

---

## 六、验证

### 6.1 启动日志

```bash
sudo docker exec MCSM-b2628e grep -E 'apiRunCommand|apiAutoRender|\[api\]' /data/logs/latest.log | tail -30
```

预期：

```
[Dynmap] apiRunCommand: /dynmap radiusrender world 0 0 1000 flat
[Dynmap] [api] ...（渲染进度信息）
```

若看到：

```
[Dynmap] apiAutoRender: disabled (no positive autorender-radius in configuration.txt)
```

说明配置项没读到，检查 `configuration.txt` 是否写对位置。

### 6.2 产物自证（不启动服务器也能验）

```bash
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapPlugin | findstr api
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar "org.dynmap.forge_1_20.DynmapPlugin$1"
javap -c -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapMod | findstr apiAutoRender
```

应分别看到：

```
public boolean apiRunCommand(java.lang.String);
public void apiAutoRender();
```

```
class org.dynmap.forge_1_20.DynmapPlugin$1 extends org.dynmap.forge_1_20.DynmapPlugin$ForgeCommandSender {
  public void sendMessage(java.lang.String);
}
```

```
invokevirtual #242   // Method org/dynmap/forge_1_20/DynmapPlugin.apiAutoRender:()V
```

### 6.3 校验装载约束

```bash
javap -p -classpath target/Dynmap-3.6-forge-1.20.jar org.dynmap.forge_1_20.DynmapMod >NUL
# 或直接看 jar 内 META-INF/mods.toml
```

`mods.toml` 中应有：

```toml
loaderVersion="[46,)"
[[dependencies.dynmap]]
    modId="minecraft"
    versionRange="[1.20,1.21)"
```

Forge 47.4.16 与 MC 1.20.1 均落在范围内。

---

## 七、版本号

默认构建产物版本号是 **`3.6-Dev`**，因为 `BUILD_NUMBER` 环境变量未设置：

```groovy
ext.buildNumber = System.getenv().BUILD_NUMBER ?: "Dev"
```

要得到 `3.6-899` 这样的版本号：

```powershell
$env:BUILD_NUMBER = '899'
.\gradlew.bat :forge-1.20:build --no-daemon
```

纯显示问题，不影响功能。
