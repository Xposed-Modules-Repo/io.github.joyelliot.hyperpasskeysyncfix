# HyperPasskey Sync Fix

针对旧款小米和 REDMI 机型移植新版 HyperOS 后的兼容修复模块。当移植包自带的新版云服务无法调用设备保留的旧 KeyBag HAL／TEE 接口、开启「同步此设备」提示「服务器繁忙」导致小米原生通行密钥无法云同步时，本模块通过小米旧版云空间恢复原生通行密钥的自动双向同步，普通密码继续走原厂同步流程。

An LSPosed module (libxposed API 102) that restores Xiaomi's native passkey cloud sync on older Xiaomi / REDMI devices ported to newer HyperOS builds still using a legacy KeyBag HAL and trusted application.

## 特性与兼容范围

- **动态适配，不锁定机型与 APK 版本**：启动时按目标系统应用的稳定特征动态解析 Hook 点并按 APK 指纹缓存；如遇不兼容变更会自动回滚停用，不影响系统正常运行。
- **安全校验**：要求旧版 Xiaomi MasterKey 已恢复并导入 TEE；本地上传或云端写入前均会核对系统安装版本、TEE 版本和旧云空间版本三方一致。
- **验证环境**：已在 Redmi Note 12 Turbo（`marble`）`OS4.0.6.0.XPCCNXM` 移植包实机验证三进程挂载、自动上传、恢复、网页验签、双向软删除与回收站恢复。
- **其他版本**：如设备未安装 LSPosed，源码仓库同时提供功能等价的 **Zygisk 独立版（ZIP）**。

## 使用方法

1. 安装本模块 APK（要求 Android 14+ / API 34+ 及支持 **libxposed API 102** 的 LSPosed）。
2. 在 LSPosed 中启用模块，确认作用域已勾选 `com.miui.cloudservice` 和 `com.miui.passwords`。
3. 重启这两个系统应用，在系统密码管理中开启「同步此设备」即可。

> 若此前安装过 `v0.19.0` 及更早版本（旧包名 `dev.localtest.xiaomicloudsync`），请先卸载旧包再安装本仓库版本并重新启用作用域。

## 源码与反馈

- 源码仓库与问题反馈：https://github.com/JoyElliot/HyperPasskeySyncFix
- 开源协议：Apache License 2.0
