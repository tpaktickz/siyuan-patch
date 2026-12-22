# siyuan-patch

只保存补丁和 GitHub Actions 工作流的薄仓库：每次构建时从官方 `siyuan-note/siyuan` 的 `dev` 分支克隆源码、打补丁，然后编译 Windows 安装包和 Android APK。

## 补丁内容

- `patches/0001-unlock-paid-features-kernel.patch`：`kernel/model/conf.go` 的 `IsPaidUser()` 恒返回 `true`。
- `patches/0002-unlock-paid-features-frontend.patch`：`app/src/util/needSubscribe.ts` 的 `needSubscribe()` 恒返回 `false`、`isPaidUser()` 恒返回 `true`。
- `patches/0003-unlock-third-party-sync-without-login.patch`：去掉第三方同步（WebDAV/S3/本地目录）对思源账号登录态的强制要求：删除 `kernel/model/sync.go` 的 `syncAdmission()` 中 `Conf.GetUser() == nil` 拦截（官方云同步仍由 `IsSubscriber()` 拦截）、调整 `kernel/model/asset_download.go` 的按需下载权限校验只对官方云要求登录，并移除 `kernel/api/sync.go` 移动端前后台切换自动同步的登录判断。
- `android/debug.p12`：自签的 debug 证书（alias `androiddebugkey`，store/key 密码都是 `android`），仅用于给 **release** 变体 APK 签名。

作用范围是客户端本地校验：第三方对象存储同步（S3/WebDAV/本地目录）、局域网同步、按需下载、第三方 Provider 的云快照管理。官方云端同步、图床、收集箱、云端提醒等仍由思源服务端校验会员身份，补丁不会绕过服务端。

## 工作流

两个平台各自是独立工作流，可以单独手动触发、单独重跑：

| 文件 | 平台 | push 触发路径 |
|---|---|---|
| `.github/workflows/build-windows.yml` | Windows 安装包 | `patches/**`、`.github/actions/**`、自身 |
| `.github/workflows/build-android.yml` | Android APK | `patches/**`、`android/**`、`.github/actions/**`、自身 |

两者的共同触发条件：

- 手动触发 `workflow_dispatch`
- 每天 UTC 18:00（北京时间 02:00）定时构建上游 `dev` 最新源码

共享的准备步骤在 `.github/actions/prepare/action.yml`：克隆上游 `dev`、打补丁、安装 Go/Node、恢复 Go 缓存、读取版本号并执行 `pnpm install`。每个平台有独立的并发组，新的 push 会取消该平台尚未完成的旧 push 构建，互不影响。

每个平台把互不依赖的编译任务放在同一步内并行执行：

- Windows：界面构建（含 Electron 二进制安装）与 Windows 内核编译并行
- Android：`gomobile` 编译 `kernel.aar`（含 gomobile 安装/初始化）与前端构建、OCR 准备、`app.zip` 打包并行

构建完成后直接发布到滚动更新的 GitHub Release，下载下来的就是原始的 exe / apk，不会被再套一层 zip（Actions Artifacts 下载时总会压缩成 zip，因此不再使用 Artifacts）：

- Windows：Release `windows-latest`，资产为 `siyuan-<version>-win.exe` 及 `SHA256SUMS-windows.txt`
  - 固定入口：<https://github.com/tpaktickz/siyuan-patch/releases/tag/windows-latest>
- Android：Release `android-latest`，资产为 `siyuan-<version>-official-release.apk` 及 `SHA256SUMS-android.txt`
  - 固定入口：<https://github.com/tpaktickz/siyuan-patch/releases/tag/android-latest>
- 每次成功构建会替换对应 Release 里的旧资产，只保留最新一份；如果只更新了其中一个平台，另一个平台的 Release 不受影响。

两个工作流开头都会清理自己的历史运行记录（`Mattraks/delete-workflow-runs`）：保留最近 3 天且至少保留最近 3 次运行，更早的会自动删除（对应旧运行的 Artifacts 也会一并清除）。

### 构建缓存

为缩短每次编译的时间，工作流复用上游 `scripts/go-cache.mjs` 生成缓存键，恢复并保存以下缓存（缓存保存失败不会影响构建结果）：

- **Go 模块与编译缓存**（`GOMODCACHE`、`GOCACHE`）：键随 `kernel/go.sum` 变化，Windows、Linux 各自一份；Android 的 `gomobile` 编译也能复用。
- **Gradle 缓存**（`~/.gradle/caches`、`~/.gradle/wrapper`）：随 `siyuan-android` 的 Gradle 包装器与构建脚本变化，Android 编译时开启 `--build-cache`。
- **Electron 下载与打包缓存**（`%LOCALAPPDATA%\electron\Cache`、`%LOCALAPPDATA%\electron-builder\Cache`）：随 `app/pnpm-lock.yaml` 变化。

首次运行缓存为空，会完整构建并保存缓存；之后运行直接命中。每次运行的摘要（上游 commit、版本号、SHA256）会写在 Actions 运行页面的 Summary 中。

## Android 签名说明

APK 由 `assembleOfficialRelease` 构建，是 **release 构建类型**：

- 不是 `debug` 变体，包名仍是 `org.b3log.siyuan`（不是 `.debug`），没有 `android:debuggable`，开启了 R8 压缩混淆和资源压缩；
- 只是签名证书使用了 debug 证书，方便免去配置 keystore secrets。因为仓库里的证书固定，后续版本可以直接覆盖安装。

如果需要上架应用商店或对外分发，请换成自己的正式 keystore 并妥善保管。

## 上游改动导致补丁冲突时

工作流会在 `git apply` 阶段直接失败，不会带着错误补丁继续构建。更新补丁的方法：

```bash
git clone --depth 1 --branch dev https://github.com/siyuan-note/siyuan.git src
cd src
git apply --verbose ../patches/0001-unlock-paid-features-kernel.patch
git apply --verbose ../patches/0002-unlock-paid-features-frontend.patch
git apply --verbose ../patches/0003-unlock-third-party-sync-without-login.patch
# 如冲突则手动修改 kernel/model/conf.go、app/src/util/needSubscribe.ts 等
git diff -- kernel/model/conf.go > ../patches/0001-unlock-paid-features-kernel.patch
git diff -- app/src/util/needSubscribe.ts > ../patches/0002-unlock-paid-features-frontend.patch
git diff -- kernel/model/sync.go kernel/model/asset_download.go kernel/api/sync.go > ../patches/0003-unlock-third-party-sync-without-login.patch
```
