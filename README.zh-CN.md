# ChromiumSync

[English](README.md) | [简体中文](README.zh-CN.md)

一款恢复第三方 Android 版 Chromium 浏览器的 Google 账号登录与同步功能的现代 LSPosed 模块。

## 功能

### 支持的功能
- **Google 账号发现与登录**：如果构建版本完整保留 `SigninManagerImpl.signin()`，则使用浏览器的原生登录流程；如果 R8 已剔除 `SigninManagerImpl.signin()`（例如 Thorium），则改用设置中的账号选择器，持久化保存主账号并重启浏览器。
- **开源版 Chrome Sync 数据类型**：书签、历史记录、打开的标签页、设置和阅读清单。
- 在基于 `libxposed` API 102 的框架上支持**热重载与动态作用域**。

### 不支持的功能
- **密码（UPM）、通行密钥和 TrustedVault 端到端加密**: 这些功能依赖闭源的 Google Play 服务后端，而开源 Chromium 构建版本不包含这些后端。请在 Chrome Sync 设置中将**密码**保持为**关闭**。
- **从浏览器内添加新的 Google 账号**:请先在 Android 系统设置中添加 Google 账号。
- **经过裁剪或使用自定义后端的衍生浏览器**: 如果浏览器移除了 Chromium 登录桥接，或用自己的同步服务取代 Google Sync，本模块将无法生效。

## 兼容性

### 要求
- Android 9 及以上（在 Android 15 和 16 上测试通过）
- 支持 `libxposed` API 101–102 的 LSPosed / Vector 等 Xposed 框架
- Play 服务
- 保留 `ProfileOAuth2TokenServiceDelegate` 的 Chromium 系浏览器（例如 Chromium 或 Thorium）

### 浏览器支持情况
| 浏览器 | 包名 | 状态 | 登录模式 | 备注 |
| --- | --- | --- | --- | --- |
| Chromium Snapshot（M162） | `org.chromium.chrome` | 已验证（`162.0.8241.0`） | 原生 | - |
| Thorium（M159） | `org.chromium.thorium` | 已验证（`159.0.8154.74`） | 回退 | - |
| Ultimatum | `org.ultimatum.ultimatum` | 标为支持（未测试） | 自动选择 | - |
| 其他 M141+ Chromium 构建版本 | 各不相同 | 实验性 | 自动选择 | 通过自动检测启用，或手动添加包名 |
| Kiwi、Cromite、Vanadium、Brave、Vivaldi、Edge、Opera、Samsung Internet、Yandex | 各不相同 | 不兼容（已排除） | — | 登录相关接口已被移除，或已替换为非 Google 同步后端 |
