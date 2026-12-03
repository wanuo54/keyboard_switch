# 输入法切换 · Keyboard Switch

一个 41 KB 的安卓小工具：**点一下桌面图标，就在「微信输入法」和「百度输入法小米版」之间来回切换**，不用每次弹出输入法选择列表。

- 没有界面，点图标即刻切换，Toast 提示切到了哪个
- 通知栏快捷磁贴，下拉通知栏也能一键切
- 长按图标可以改成任意两个输入法
- 不联网，不读通讯录 / 剪贴板 / 位置 / 相册
- 只申请 `WRITE_SECURE_SETTINGS` 一个权限
- 只用 Android 框架自带 API，无第三方库

## 安装

1. 下载 [ImeSwitch-v1.3.apk](ImeSwitch-v1.3.apk)
2. 手机上点开安装，允许一次「未知来源」
3. 装完点图标试一下

## 授权（只需一次）

Android 不允许普通应用修改默认输入法，需要一次性授予 `WRITE_SECURE_SETTINGS`。这个权限**不在系统设置里**，只能用 adb 或 Shizuku 授一次：

```bash
adb shell pm grant com.dsh.imeswitch android.permission.WRITE_SECURE_SETTINGS
```

- **有电脑**：手机开「USB 调试」并选「传输文件」模式，电脑装 platform-tools，连上后跑上面那条
- **没有电脑**：装 Shizuku，用 Shizuku 的终端跑同一条命令（Shizuku 本身也要靠电脑或无线调试激活）
- **都没有**：不授权也能用，点图标会退回系统输入法选择器，多点一下

验证是否授权成功：

```bash
adb shell dumpsys package com.dsh.imeswitch | grep WRITE_SECURE
# 看到 granted=true 即可
```

## 使用

| 操作 | 效果 |
| --- | --- |
| 点桌面图标 | 立刻切换，Toast 提示切到了哪个 |
| 下拉通知栏点「输入法切换」磁贴 | 同上（部分系统需先把磁贴拖进快捷栏） |
| 长按桌面图标 →「选择两个输入法」 | 换成任意两个输入法 |

说明：

- 两个输入法都要在系统里启用过，否则会提示切换失败
- 当前输入法既不是 A 也不是 B 时，会切回 A（默认是微信输入法）
- 自动识别依据包名：`com.tencent.wetype`（微信输入法）、`com.baidu.input_mi`（百度输入法小米版）、`com.baidu.input`（百度输入法）

## 原理

1. 点图标进入一个透明、无界面的 Activity，立即执行切换后结束
2. 输入法清单来自两处：系统 `InputMethodManager` 的已启用列表，以及 `PackageManager` 查询带 `android.view.InputMethod` 的服务。清单里声明了 `<queries>`，否则 Android 11+ 的包可见性会让应用只看到一部分输入法
3. 当前是 A 就切 B，否则切 A
4. 实际切换是写 `Settings.Secure.DEFAULT_INPUT_METHOD`，必要时先把目标补进 `enabled_input_methods`，写完读回核对
5. 没有权限或写入失败时，退回 `showInputMethodPicker()`

## 兼容性

- Android 7.0 及以上（minSdk 24，targetSdk 34）
- 小米 / Redmi（HyperOS、MIUI）实测可用
- 个别 ROM 会拦截第三方写默认输入法，此时只能退回系统选择器
- 工作资料、手机分身里的应用需要在该用户下单独授权

## 从源码构建

不需要 Android Studio / Gradle，`app/build.sh` 用命令行全套完成：

```bash
# 依赖：JDK 17+、aapt、zipalign、apksigner、r8.jar、android.jar(API 34)
cd app && ./build.sh
# 产物 build/ImeSwitch.apk
```

源码结构：

```
app/AndroidManifest.xml
app/src/com/dsh/imeswitch/ImeSwitcher.java   # 枚举、识别、切换逻辑
app/src/com/dsh/imeswitch/MainActivity.java  # 点击入口与失败提示
app/src/com/dsh/imeswitch/SwitchTile.java    # 通知栏磁贴
app/build.sh                                 # aapt + javac + d8 + apksigner
```

打包好的源码在 [ime-switch-source.zip](ime-switch-source.zip)。

## 版本

- **1.3** 修复「已启用」判断，改用系统输入法服务的启用列表（部分 ROM 的 `enabled_input_methods` 不同步）
- **1.2** 切换失败时显示具体原因、目标 / 当前 ID、权限状态，可一键复制
- **1.1** 用 PackageManager 补全输入法清单，支持切换时自动启用目标输入法
- **1.0** 首个版本

## 隐私

应用不申请网络权限，也不读取通讯录、剪贴板、位置、相册；只写系统输入法设置。安装包未上架任何应用商店，自签名，安装时出现「未知来源」提示属正常现象。
