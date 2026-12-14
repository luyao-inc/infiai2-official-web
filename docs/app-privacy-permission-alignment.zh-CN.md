# 隐私政策与客户端权限对齐说明（华为上架驳回整改 · App 端配对调整）

- 整理日期：2026-12-14
- 政策依据版本：灵谐移动客户端 **1.1.2+66**（`infiai2-flutter` HEAD `48a389b`）
- 涉及仓库：
  - 官网政策（已改完）：`infiai2-official-web`
  - 需配对调整：`infiai2-flutter`
- 政策地址（App 内使用，未变）：中文 `https://lingxie.net/privacy/`、英文 `https://lingxie.net/en/privacy/`
- 关联文档：[`docs/miit-sdk-privacy-rectification.zh-CN.md`](miit-sdk-privacy-rectification.zh-CN.md)（工信部 SDK 公示整改）

> 建议落库路径：`infiai2-flutter/docs/app-privacy-permission-alignment.zh-CN.md`
> 行号均以 HEAD `48a389b` 为准，改动前请以实际代码为准复核。

---

## 一、背景

华为应用市场驳回 1.1.1（2026-12-02 提交）的两个可见问题：

1. **用户隐私**：应用内隐私政策未突出明示处理的敏感个人信息。
2. **用户隐私**：拒绝【悬浮窗】权限后，杀进程重启仍弹窗索要悬浮窗权限。

处理结论：

- 问题 1 已在**官网政策**侧完成（敏感信息高亮区块 + 2.6 权限说明表 + 按 1.1.2 实际权限/SDK 校准中英文页面），App 内打开的就是该 URL，**无需改包内链接**。
- 问题 2 的代码修复已合入（`6bd102b` 移除启动期自动申请悬浮窗权限，见 `lib/core/controller/im_controller.dart:160` 注释与 `onSyncServerFinish`），但被驳回的是 1.1.1，**必须重新打包提审**。
- 本文件 = App 端为使「代码实际行为 ↔ 政策表述 ↔ 用户看到的首启弹窗」三者一致所需的最小改动清单。

---

## 二、必改项（P0，随下一次提审一起发版）

### 2.1 隐私政策版本号 3 → 4

文件：`openim_common/lib/src/config.dart:168`

```dart
/// 隐私政策版本；官网政策更新（含第十二节 SDK 目录）后递增，将触发用户重新确认
static const int privacyPolicyVersion = 4;   // 原为 3
```

影响链路（已核对，改常量即可生效）：

| 位置 | 逻辑 |
| --- | --- |
| `openim_common/lib/src/utils/data_sp.dart:58` | `hasAcceptedPrivacyPolicy()` 返回 `accepted >= Config.privacyPolicyVersion` |
| `openim_common/lib/src/utils/data_sp.dart:63` | `setPrivacyPolicyAccepted()` 以当前版本号写入本地 |
| `openim_common/lib/src/utils/privacy_consent.dart:25` | `ensureAccepted()` 未通过则弹首启弹窗，拒绝则 `SystemNavigator.pop()` |

验收：已同意过 v3 的存量账号，升级后再次启动必须重新弹出首启同意弹窗；同意后本地记录为 4。

### 2.2 首启弹窗的「生效日期」与政策不一致

政策现行口径：**生效日期 2026年05月20日 · 最近更新 2026年12月14日**。
首启弹窗现值（与政策不符，审核会交叉比对）：

| 文件 | 键 | 现值 | 建议值 |
| --- | --- | --- | --- |
| `openim_common/lib/src/res/lang/zh_CN.dart:2171` | `privacyConsentEffectiveDate` | `生效日期：2026年06月09日` | `生效日期：2026年05月20日（最近更新：2026年12月14日）` |
| `openim_common/lib/src/res/lang/en_US.dart:2212` | `privacyConsentEffectiveDate` | `Effective: June 9, 2026` | `Effective: May 20, 2026 (Last updated: December 14, 2026)` |

> 若产品主张「6 月 9 日」才是对 App 生效的日期，则应改**官网政策**的生效日期而非弹窗；两边必须一致，不要各写一套。

### 2.3 重新打包提审

- 版本号须 > 1.1.1，且包含 `6bd102b`（悬浮窗启动期自动申请移除）。
- 提审前用 2.1/2.2 的改动一起出包，避免「政策升版但包内仍是 v3」导致存量用户看不到新政策。
- 应用市场后台「隐私政策」URL 保持 `https://lingxie.net/privacy/`，无需变更。

---

## 三、建议项（P1，可与 P0 同批或下一版）

### 3.1 删除 iOS 未使用的用途声明（避免"声明了却不用"被质询）

文件：`ios/Runner/Info.plist`

| 行 | 键 | 处置 | 理由 |
| --- | --- | --- | --- |
| 120-125 | `NSLocationAlwaysAndWhenInUseUsageDescription`、`NSLocationAlwaysUsageDescription`、`NSLocationWhenInUseUsageDescription` | **删除** | 业务不申请定位：`geolocator` 未被调用，`Permissions.location()` 无调用方，Android 未声明定位权限；位置消息只展示消息内经纬度 |
| 110-111 | `NSAppleMusicUsageDescription` | **删除** | 未使用 MediaPlayer/音乐库，文案还是相册用途的模板残留 |
| 116-119 | `NSCameraUsageDescription`、`NSMicrophoneUsageDescription`、`NSFaceIDUsageDescription` | 保留 | 相机、语音/通话、应用锁在用 |
| 128-131 | `NSPhotoLibraryAddUsageDescription`、`NSPhotoLibraryUsageDescription` | 保留 | 选图/保存图片在用 |
| 112-115 | `NSBluetoothAlwaysUsageDescription`、`NSBluetoothPeripheralUsageDescription` | 保留 | 通话蓝牙耳机（Android 侧仅 `BLUETOOTH_CONNECT`） |

> 删除后若线上出现系统定位授权框，说明仍有插件在触发，需定位到具体插件后再恢复声明——当前代码路径不应出现。

### 3.2 清理未使用的权限封装（防止未来误接线）

文件：`openim_common/lib/src/utils/permissions.dart`

| 行 | 方法 | 现状 | 建议 |
| --- | --- | --- | --- |
| 47-54 | `location()` | 全仓无调用方 | 删除，或加注释「未启用，禁止接线前先改政策」 |
| 56-63 | `speech()` | 全仓无调用方（语音识别走 `android.speech.RecognitionService` 的 queries，非运行时权限） | 同上 |
| 90-95 | `ignoreBatteryOptimizations()` | 无调用方；`utils.dart:1619` 已设 `shouldRequestBatteryOptimizationsOff: false` | 删除或标注未启用 |

已确认**在用**的权限入口（与政策 2.6 表一致）：

| 权限 | 触发点 |
| --- | --- |
| 麦克风 | `openim_common/lib/src/widgets/chat/chat_voice_record_bar.dart:162`（按住录音）、`chat_input_box.dart:750`、`rich_text_input_box.dart:67`、`lib/pages/chat/chat_logic.dart:3132`（语音通话） |
| 相册 | `openim_common/lib/src/widgets/chat/chat_toolbox.dart:31`（Android 端直接放行，走系统照片选择器） |
| 相机 | `qr_code_scanner_plus`（扫码）、拍照入口（image_picker） |
| 通知 | 仅 `lib/pages/mine/message_notification_settings/message_notification_settings_logic.dart:85`（用户主动开启） |
| 悬浮窗 | 仅 `openim_live/lib/src/live_controller.dart:104` 做 `isGranted` 判断，**无任何 request 调用** |
| 生物识别 | `local_auth`（开启应用锁后首次解锁） |
| 安装未知应用 | `lib/utils/upgrade_manager.dart`（点击「立即升级」） |
| 蓝牙 | 仅 `BLUETOOTH_CONNECT`，由通话插件在连接已配对耳机时使用，无扫描 |

### 3.3 若以后要启用「发送位置」

必须同时做三件事，否则政策再次失真：

1. `RichTextInputBox` 的 `showLocationIcon` 接上处理函数并调用 `Permissions.location()`；
2. Android 声明 `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`，iOS 恢复 `NSLocationWhenInUseUsageDescription`；
3. 官网政策同步：高亮区块「不收集精确位置」改为「收集」、2.6 表新增定位行、12.7 移除相关说明，并升 `privacyPolicyVersion`。

---

## 四、政策 ↔ 客户端一致性核对表

政策章节：2.6 系统权限申请与使用说明（移动客户端）。请逐行确认，如有不符以代码为准改政策或改代码，不要两边各说一套。

| 政策表述 | 客户端证据 | 状态 |
| --- | --- | --- |
| 相机：点击拍照/扫码时申请，拒绝仅影响拍照与扫码，可改用相册 | 扫码/拍照入口即触发 | 待确认 |
| 麦克风：按住录音或发起通话时申请 | 见 3.2 触发点 | 待确认 |
| 相册：点击相册经系统照片选择器逐次选取；Android 不申请存储与媒体读取权限 | `chat_toolbox.dart:31` + `permissions.dart:65-77` + Manifest `tools:node="remove"`（第 8-16 行） | 待确认 |
| 通知：在「我的—消息通知设置」开启系统通知时申请 | `message_notification_settings_logic.dart:85` | 待确认 |
| 悬浮窗：不会主动弹窗申请；未授权时降级，不影响通话 | `im_controller.dart:160`、`live_controller.dart:104` | 待确认 |
| 安装未知应用：点击「立即升级」后申请 | `upgrade_manager.dart` | 待确认 |
| 忽略电池优化：**不会主动申请**，用户可自行在系统设置加入白名单 | `utils.dart:1619` 关闭自动请求；`Permissions.ignoreBatteryOptimizations` 无调用 | 待确认（需删除 3.2 死代码后彻底成立） |
| 蓝牙（连接）：仅连接已配对耳机，不扫描、不取位置 | Manifest 第 39-46 行仅 `BLUETOOTH`(maxSdk 30)/`BLUETOOTH_ADMIN`/`BLUETOOTH_CONNECT` | 待确认 |
| 生物识别：开启应用锁后首次解锁时由系统弹出 | `local_auth` 调用点 | 待确认 |
| **不申请**定位、通讯录、短信、通话记录、`READ_PHONE_STATE`；不读 IMEI/序列号/MAC | Manifest 无对应声明；`device_info_plus` 仅取 `version.sdkInt`/`systemVersion` 拼日志头 | 待确认 |
| 设备标识为首次启动本地生成的随机 UUID | `DataSp.getDeviceID()` | 待确认 |
| 实名认证：仅提现前提交姓名 + 身份证号 | `/claw/account/realname/start` 调用点 | 待确认 |
| iOS 端会员/Token 走 Apple 内购（StoreKit） | `in_app_purchase` + `billing_api.dart` | 待确认 |

Android 已声明权限速查（`android/app/src/main/AndroidManifest.xml`）：`INTERNET`(4)、`RECORD_AUDIO`(17)、`ACCESS_WIFI_STATE`(18)、`ACCESS_NETWORK_STATE`(19)、`SYSTEM_ALERT_WINDOW`(20)、`WAKE_LOCK`(21)、`POST_NOTIFICATIONS`(22)、`FOREGROUND_SERVICE`(23)、`FOREGROUND_SERVICE_SPECIAL_USE`(25)、`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`(26)、`REQUEST_INSTALL_PACKAGES`(28)、`CAMERA`(33)、`CHANGE_NETWORK_STATE`(34)、`MODIFY_AUDIO_SETTINGS`(35)、`VIBRATE`(36)、`RECEIVE_BOOT_COMPLETED`(37)、`BLUETOOTH`/`BLUETOOTH_ADMIN`(39-44)、`BLUETOOTH_CONNECT`(46)、`REORDER_TASKS`(49)、`USE_BIOMETRIC`(56)；已 `tools:node="remove"`：`WRITE_EXTERNAL_STORAGE`、`READ_EXTERNAL_STORAGE`、`READ_MEDIA_IMAGES/VIDEO/VISUAL_USER_SELECTED`、`READ_MEDIA_AUDIO`、`GET_TASKS`。

---

## 五、真机自测清单（提审前必跑）

1. **首启合规**：全新安装 → 首启弹窗出现前不得初始化第三方 SDK、不得弹出任何系统权限框（重点看悬浮窗）。
2. **华为问题 2 复现步骤**：注册登录 → 进入应用 → 触发并拒绝悬浮窗授权 → 杀进程重启 → **不得出现悬浮窗权限弹窗**；仅在后台收到音视频来电时按降级方式提醒。
3. **权限逐项**：对 2.6 表中每个权限，走一遍触发路径，记录拒绝后的提示文案与功能降级是否符合政策描述。
4. **政策版本生效**：已同意 v3 的账号升级到新包 → 重启必弹首启同意弹窗 → 同意后不再重复弹。
5. **内嵌页一致性**：「我的—账号设置」内隐私政策入口打开的页面上，能看到「【重要提示】我们处理的敏感个人信息」高亮区块与 2.6 权限表（若打不开，先查 WebView 缓存）。
6. **双语文案**：切换英文后首启弹窗日期、隐私页 `en` 版本均需与新政策一致。

---

## 六、后续变更约定

- 官网政策改动（新增/删除 SDK、权限、敏感信息类型）→ **必须**同批递增 `Config.privacyPolicyVersion`，并在应用市场后台核对政策 URL 未变。
- App 端新增任何运行时权限 → 先在官网政策 2.6 表补行，再发版；顺序反了就会被按「未告知收集」判定。
- 本文件与 [`miit-sdk-privacy-rectification.zh-CN.md`](miit-sdk-privacy-rectification.zh-CN.md) 一起作为渠道复查时的整改留痕。

---

## 七、提交建议

- App 仓库单次提交，提交信息示例：`fix(privacy): 政策版本升至 4，首启弹窗生效日期对齐官网，清理未使用权限声明`
- 官网仓库提交信息示例：`隐私政策：按客户端 1.1.2 实际权限与 SDK 校准，新增敏感信息高亮区块与权限说明表`
- 两仓提交在提审说明中互相引用（政策 URL 未变，仅内容更新）。
