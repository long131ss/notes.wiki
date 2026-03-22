# Android 开发环境部署总结（Ubuntu 20.04 / TemiGuard）

## 1. 目标与环境基线

### 开发目标
- 在 `Ubuntu 20.04` 上搭建 Android 开发环境
- 基于 `temi-Go` 改造 `TemiGuard` 项目
- 目标设备为机器人平板，Android 11
- 当前代码仓库使用正式 git checkout：`/home/jack/codex_ws/temi-Go-live`

### 当前关键版本
- OS：`Ubuntu 20.04`
- JDK：`17`
- Android Studio：稳定版
- Android SDK Platform：`30`（Android 11）
- 项目 Gradle：`8.6`
- AGP：`8.2.2`
- Kotlin：`1.9.22`

### 当前项目路径
- 正式仓库：`/home/jack/codex_ws/temi-Go-live`
- APK 输出目录：`/home/jack/codex_ws/temi-Go-live/app/build/outputs/apk/debug/`

---

## 2. Ubuntu 20.04 上 Android 开发环境安装

### 2.1 安装基础依赖
先安装常用工具和 JDK：

```bash
sudo apt update
sudo apt install -y git curl wget unzip zip adb openjdk-17-jdk
```

### 2.2 验证 Java 环境

```bash
java -version
javac -version
```

期望看到 `17.x`。

### 2.3 安装 Android Studio
Android Studio 可以通过官网下载 Linux 版本后解压安装。

示例：

```bash
cd ~/Downloads
tar -xzf android-studio-*.tar.gz
sudo mv android-studio /opt/android-studio
/opt/android-studio/bin/studio.sh
```

### 2.4 安装 Android SDK 组件
在 Android Studio 的 SDK Manager 中至少安装：

- `Android SDK Platform 30`
- `Android SDK Build-Tools`
- `Android SDK Platform-Tools`
- `Android SDK Command-line Tools (latest)`

### 2.5 配置环境变量
将以下内容加入 `~/.bashrc`：

```bash
export ANDROID_SDK_ROOT=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_SDK_ROOT/platform-tools
export PATH=$PATH:$ANDROID_SDK_ROOT/cmdline-tools/latest/bin
```

生效：

```bash
source ~/.bashrc
```

### 2.6 验证 Android 工具链

```bash
adb version
sdkmanager --list_installed
```

---

## 3. 机器人设备联调准备

### 3.1 机器人平板侧准备
需要开启：

- 开发者选项
- USB debugging

### 3.2 检查设备连接

```bash
adb devices
```

如果能看到设备序列号，说明 `adb` 联调已通。

---

## 4. 项目获取方式

### 4.1 早期方式
一开始基于 ZIP/快照目录工作，不利于后续 git 管理。

### 4.2 当前正式方式
最终采用 HTTPS 拉取正式仓库：

```bash
git clone https://github.com/robotemi/temi-Go.git /home/jack/codex_ws/temi-Go-live
```

当前正式仓库位置：

```bash
/home/jack/codex_ws/temi-Go-live
```

当前功能分支：

```bash
feature/temiguard-phase2
```

---

## 5. 项目构建与打包

### 5.1 编译 Kotlin 代码

```bash
cd /home/jack/codex_ws/temi-Go-live
./gradlew :feature-delivery:compileDebugKotlin :app:compileDebugKotlin
```

### 5.2 运行单元测试

```bash
./gradlew :feature-delivery:testDebugUnitTest --tests "*HomeViewModelTest"
```

### 5.3 打包 APK

```bash
./gradlew :app:assembleDebug
```

### 5.4 APK 输出路径

```bash
/home/jack/codex_ws/temi-Go-live/app/build/outputs/apk/debug/app-debug.apk
```

---

## 6. 实际遇到的问题与处理记录

## 6.1 `./gradlew` 提示下载 `gradle-8.6-bin.zip`

### 现象
在项目根目录运行：

```bash
./gradlew --version
```

会看到：

```text
Downloading https://services.gradle.org/distributions/gradle-8.6-bin.zip
```

### 原因
项目目录下的 `gradle/wrapper/` 只是 wrapper 配置，不是真正的 Gradle 发行包。
真正下载的 Gradle 在：

```bash
/home/jack/.gradle/wrapper/dists/
```

此次问题的根因是：
- `~/.gradle/wrapper/dists/gradle-8.6-bin/` 下存在一份**损坏的缓存目录**
- wrapper 命中了那份损坏缓存，而不是完整缓存
- 所以即使系统里已经有另一份完整的 `Gradle 8.6`，wrapper 仍然会重新下载

### 当时定位到的坏缓存目录

```bash
/home/jack/.gradle/wrapper/dists/gradle-8.6-bin/afr5mpiioh2wthjmwnkmdsd5w
```

里面只有：
- `gradle-8.6-bin.zip.part`
- `gradle-8.6-bin.zip.lck`

说明下载未完成。

### 正常缓存目录示例

```bash
/home/jack/.gradle/wrapper/dists/gradle-8.6-bin/9kfl6m3v6ux5ki4g2exnpl853/gradle-8.6
```

### 处理办法
删除坏缓存目录：

```bash
rm -rf /home/jack/.gradle/wrapper/dists/gradle-8.6-bin/afr5mpiioh2wthjmwnkmdsd5w
```

然后重新执行：

```bash
cd /home/jack/codex_ws/temi-Go-live
./gradlew --version
```

重新下载完成后，wrapper 恢复正常。

### 额外说明
如果只是想临时绕过 wrapper，也可以直接使用已经缓存好的 Gradle 二进制：

```bash
/home/jack/.gradle/wrapper/dists/gradle-8.6-bin/9kfl6m3v6ux5ki4g2exnpl853/gradle-8.6/bin/gradle --version
```

---

## 6.2 RTSP 推流库兼容问题

### 现象
最初选用 `RootEncoder` 时，使用较新的依赖版本会出现：
- 需要 `compileSdk 35`
- 需要 `AGP 8.6+`
- Kotlin 元数据版本不兼容

### 根因
项目本身是：
- `AGP 8.2.2`
- `compileSdk 34`
- Kotlin `1.9.22`

而新版本 RootEncoder 依赖链会拉入过新的：
- `androidx.camera 1.5.2`
- `androidx.media3 1.9.0`
- Kotlin 2.2 metadata

### 处理办法
最终处理为：
- 不使用 `extra-sources`
- 保留 `RootEncoder library`
- 将版本锁定为兼容当前工程的：

```toml
rootEncoder = "2.4.5"
```

位置：

```bash
gradle/libs.versions.toml
```

---

## 6.3 `temi-Go` 工作目录不是正式 git 仓库

### 现象
早期在快照目录中直接修改，后续不方便：
- 看 diff
- 建分支
- 提交 commit
- 推远端

### 处理办法
重新拉正式仓库：

```bash
git clone https://github.com/robotemi/temi-Go.git /home/jack/codex_ws/temi-Go-live
```

然后把当前改动迁移过去，后续都在 `temi-Go-live` 里工作。

---

## 6.4 App 安装后无视频预览、地点列表为空

### 现象
安装 APK 后：
- 预览区域没有图像
- SDK 读取地点为空

### 根因 1：temi SDK 初始化接入不完整
之前 app 没有正确调用：

```kotlin
Robot.getInstance().onStart(activityInfo)
```

导致 temi SDK 初始化链路不完整。

### 根因 2：MAP 权限申请条件写错
之前把 `Permission.MAP` 申请限制在 kiosk 条件内，这会导致：
- 非 kiosk 场景下不会申请地图权限
- 进而读不到 locations

### 根因 3：robot ready / preview attach 启动顺序不合理
视频预览链路一开始是：
- 先启动 streaming
- 后 attach preview view

这样会导致：
- camera 已启动
- preview surface 没正确接上
- 最终看到黑屏或无图像

### 处理办法
后续已修正为：
- 在 `MainActivity` 中补上 temi SDK 的 `onStart(activityInfo)` 调用
- 在 `RealTemiNavigationController` 中补初始 ready 同步
- 单独申请 `MAP` 权限，不再错误绑定 kiosk 条件
- 改为 **先 attach `OpenGlView`，再创建/启动相机**

相关文件：
- `app/src/main/java/com/robotemi/go/ui/MainActivity.kt`
- `feature-delivery/src/main/java/com/robotemi/go/feature/delivery/ui/home/RealTemiNavigationController.kt`
- `feature-delivery/src/main/java/com/robotemi/go/feature/delivery/ui/home/VideoStreamService.kt`

---

## 7. 当前推荐的日常操作命令

### 7.1 编译

```bash
cd /home/jack/codex_ws/temi-Go-live
./gradlew :feature-delivery:compileDebugKotlin :app:compileDebugKotlin
```

### 7.2 测试

```bash
./gradlew :feature-delivery:testDebugUnitTest --tests "*HomeViewModelTest"
```

### 7.3 打包 APK

```bash
./gradlew :app:assembleDebug
```

### 7.4 安装 APK

```bash
adb install -r /home/jack/codex_ws/temi-Go-live/app/build/outputs/apk/debug/app-debug.apk
```

### 7.5 查看当前分支

```bash
git -C /home/jack/codex_ws/temi-Go-live branch --show-current
```

---

## 8. 后续复用时的检查清单

每次换机器或重新部署时，优先检查以下内容：

### 系统与工具链
- [ ] `java -version` 是否为 `17`
- [ ] `adb version` 是否可用
- [ ] `ANDROID_SDK_ROOT` 是否正确
- [ ] Android SDK Platform 30 是否已安装

### Gradle
- [ ] `./gradlew --version` 是否能正常运行
- [ ] `~/.gradle/wrapper/dists/` 中是否存在完整的 `gradle-8.6`
- [ ] 是否存在 `.part` / 异常 `.lck` 残留目录

### 项目
- [ ] 当前是否在正式仓库 `temi-Go-live`
- [ ] 当前是否在正确分支 `feature/temiguard-phase2`
- [ ] 能否通过 `:app:assembleDebug`

### 设备联调
- [ ] `adb devices` 是否看到机器人
- [ ] 机器人是否开启开发者模式 / USB debugging
- [ ] temi 设备是否已保存 locations
- [ ] App 是否获得相机权限与 temi 地图权限

---

## 9. 当前结论

目前 Android 开发环境已经可用，`temi-Go-live` 项目也具备：
- 正式 git 仓库
- 可编译构建
- 可打 debug APK
- 已记录关键踩坑点

后续如果重新搭环境，优先复用本文件中的：
- 安装步骤
- 构建命令
- Gradle 缓存故障排查方法
- temi SDK 初始化与权限检查点

