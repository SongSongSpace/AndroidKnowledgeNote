# Google Play 上架流程

准备首次上架或更新时，先确认账号是否有 Production 权限、产物能否覆盖安装、申报是否反映当前版本，以及审核通过后何时发布。以下为 Play Console 官方流程，核对日期 2026-11-30。

## 首次发布前

1. 注册相应类型的开发者账号并完成要求的身份验证。注册指南列出一次性 25 美元费用。创建应用前确认生产 `applicationId`，发布后的既有应用继续沿用原包名。准备图标、截图、说明、应用内容申报及隐私政策；按 Console 要求处理内容分级、数据安全、广告、审核访问和国家/地区。测试环境、生产环境以及属同一应用的配置要分别核对。[注册账号](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en) · [创建与发布](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en)。
2. 生成用上传密钥签名的 AAB，配置 Play App Signing。上传密钥与 Play 向设备交付 APK 使用的签名密钥用途不同，分别记录证书及托管方。上传密钥丢失时，可按 Play App Signing 流程请求重置。Play 根据 AAB 向设备生成优化 APK。2021 年 8 月前创建的旧应用按官方列出的 APK 例外核对。Firebase 或 `google-services.json` 只按项目实际使用的集成配置。[应用签名](https://developer.android.com/studio/publish/app-signing) · [发布包要求](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en)。
3. 检查版本号、目标 API 和申报。2026-08-31 起官方规则为普通移动应用新包及更新目标 API 36 或更高，Wear OS 与 Automotive 为 35，TV 与 XR 为 34。既有应用对新用户的可见性有单独门槛，提交前还需看该账号的 Console 通知与设备类别。[目标 API 要求](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en)。

## 选择测试轨道和提交 Production

- **Internal testing** 供小范围验证生产构建。发布轨道版本、加入测试账号或群组，并把 opt-in 链接交给测试者。首次发布或部分账号的审核和传播需要时间。
- **Closed testing** 供指定测试者验证。对 2023-11-13 后创建的个人账号，官方要求申请 Production 时至少 12 名测试者已连续加入 14 天，满足后还要提交生产权限申请。原笔记的 20 人是旧口径。组织账号按实际控制台和产品规则核对。
- **Open testing** 适合公开扩大测试范围。受新个人账号要求的应用获得 Production 权限后才能使用这个轨道，公测本身并非每次发布必经。
- **Production** 选择国家/地区和要发布的构建，写版本说明，检查 Publishing overview 并送审。首次发布后续状态以控制台为准，首次发布不支持管理式发布，也不能选择灰度百分比。既有应用更新可按适用条件使用管理式发布与分阶段放量。审核时长以控制台状态为准，官方说明某些账号可能需要七天或更久。[测试轨道](https://support.google.com/googleplay/android-developer/answer/9845334?hl=en) · [新个人账号测试要求](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en) · [推出版本](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en) · [发布状态](https://support.google.com/googleplay/android-developer/answer/9859751?hl=en)。

## 更新旧包与处理异常

- 旧包沿用包名和签名关系，使用比既有发布版本更高且未使用过的 `versionCode`。上传符合要求的产物，复核设备与升级路径，更新受该版本影响的商店资料和声明。启用代码优化时按发布变体归档映射，见 [[操作与方案/Android/R8混淆与崩溃堆栈还原]]。
- 原笔记记录了测试者点击下载出现 **Item Not Found** 的线索，未附控制台状态或回执。可先核对当前 Play 登录账号、白名单或群组、opt-in、轨道是否发布，以及设备兼容和传播状态。逐项排除后再归因，审核未完成只是可能性之一。
- 审核被拒时先查政策状态和 Publishing overview，确认受影响的构建、商店资料或声明后修正和重新送审。根据控制台提示处理旧的在审变更。详见 [[故障与复盘/发布/Google Play审核被拒经验汇总]]。[审核及发布控制](https://support.google.com/googleplay/android-developer/answer/9859654?hl=en)。

本文已核对官方流程和原有经验线索，账号界面和真实发布结果待具体应用验证。
