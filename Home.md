# SandIAM 文档

## 版本更新

[查看版本变化、发布状态与升级影响](Changelog)。升级前先读这一页，再按版本与安装指南核对目标环境。

SandIAM 为 SandAdmin 提供客户主体、应用、环境、身份、策略、服务授权与审计。应用负责自己的业务对象和业务规则，SandIAM 负责判断身份与访问范围。

当前已公开正式版本为 **0.8.4**；变化和升级影响见上方版本更新。安装、包校验、第一次使用和版本页已按当前公开版整理；其余高级接入指南保留历史说明，使用前核对适用版本。数据库仅 PostgreSQL，具体包与验证范围以版本更新中的 Release 为准。

## 从你的任务开始

选型或核对完整能力边界，见[SandIAM 与 Casdoor 完整对比](Comparison-with-Casdoor)，包含原需求七个领域、协议方向、Casbin 职责及分版本验收证据。

| 你要做什么 | 阅读顺序 | 完成标志 |
| --- | --- | --- |
| 首次部署 | [包校验](Release-package-verification) → [安装与升级](Installation-and-upgrade) → [配置](Configuration-reference) | SandPackage 安装明确成功、菜单和独立门户可打开，并完成隔离验证 |
| 第一次管理应用 | [第一次使用](First-use) → [管理员操作](Administrator-guide) | 客户主体、应用、环境归属正确；允许、拒绝、撤销和审计结果一致 |
| 使用应用账号 | [应用用户操作](Application-user-guide) | 从应用的 HTTPS 门户登录，能管理自己的会话与安全设置 |
| 接入业务服务 | [应用接入](Application-integration) → [Webman 示例](Webman-integration) 或 [机器调用](Machine-service-integration) | 副作用前验权，拒绝和撤销均有效，两端审计可关联 |
| 维护环境 | [安全加固](Security-hardening) → [备份恢复](Backup-and-restore) → [排障](Troubleshooting) | 备份已实际恢复验证，秘密与审计有明确负责人 |

## SDK 与接口目录

- [PHP SDK](PHP-SDK)、[TypeScript SDK](TypeScript-SDK)、[Dart / Flutter SDK](Dart-SDK)：分别说明安装前提、用户认证、机器上下文和独立管理面客户端。
- [OpenAPI 接口导入](OpenAPI-import)：先预检，再将接口映射到当前应用已有资源和已发布动作。
- [独立业务 consumer](Standalone-consumer)、[机器 provider 与 caller](Machine-service-provider)：隔离环境的完整示例入口；源码和离线检查不替代真实运行。

参与开发见[开发入口](Development)，核对旧版本升级前提见[升级版本参考](Upgrade-history)。

详细操作文档的维护入口统一在本 Wiki。本次源码整改后的后续构建不再复制整套指南；已公开 v0.8.3 的 1053 条目 ZIP 保留原载荷，本轮不重打包或替换发行件。离线操作前取得所选版本对应的指南。

源码目录和构建校验见 [开发入口](Development)与[构建校验](Build-tools)。
