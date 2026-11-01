# 升级版本参考

本页只覆盖 0.7.x 区间内逐段升级的前提（0.7.0 → 0.7.1 → 0.7.2 → 0.7.3），用于核对历史环境，不表示列出的版本已经正式发布。

0.7.3 之后版本的升级前提、账本条数和可升级起点不在本页：当前操作入口见[安装与升级](Installation-and-upgrade)，适用范围和兼容条件见[版本与兼容性](Version-and-compatibility)。

### 0.7.0 升级到 0.7.1

此正常升级只适用于账本已精确完成 `001–037` 的 0.7.0 安装。SandPackage 会先核验账本身份、
账本结构和 86 张 SandIAM 表，再执行原始迁移 `038`；成功后账本必须有 39 行且最大修订号为 38。
038 仍记录为 `package_version=0.7.0`，这是已发布迁移身份的一部分，不是版本标记错误。
生成的 `update.sql` 将这项 preflight 与原始 `038` 主体组合为同一个显式 PostgreSQL 事务：任一
语句失败时，该生命周期事务会回滚。此事务组合不改变 SandPackage 对数据库阶段之后失败的恢复流程。

不要把恢复记录改为 FAILED，也不要手工补账本或执行 SQL。0.7.1 正常包不声明 `0.6.0 → 0.7.1`
直升，也不携带历史 recovery descriptor；若环境属于历史 0.6.0 失败升级，必须使用当时候选和宿主
已验收的恢复程序，而不是此包。

### 0.7.1 升级到 0.7.2

此正常升级只适用于账本已精确完成 `001–038` 的 0.7.1 安装。SandPackage 会先核验 39 条账本
身份、账本结构、`sand_iam_service_grant.data_class` 的既有非空结构和 revision 038 的保留索引，
再依次执行迁移 `039`、`040`。039 只解除该列的非空约束，保留 `varchar(32)`、`internal`
默认值、既有数据和检查约束；040 允许匿名 Passkey challenge 在验证成功后绑定已解析身份，
其他 challenge 仍必须绑定身份。成功后账本必须有 41 行且最大修订号为 40。

生成的 `update.sql` 将 0.7.2 preflight 与 039、040 组合在同一个显式 PostgreSQL 事务中。
缺失、多余、摘要冲突或结构不匹配均在 039 前关闭失败；任一语句失败时整段事务回滚。不要从
0.7.0 跨版本直接升级到 0.7.2，也不要手工清空 `data_class`、解除约束、补写 039/040 账本或
重复执行 `update.sql`。

### 0.7.2 升级到 0.7.3

此正常升级只适用于账本已精确完成 `001–040` 的 0.7.2 安装。SandPackage 会先核验 41 条账本
身份、账本结构、修订 039 的可空服务授权数据分级列和修订 040 的 Passkey challenge 约束，
再执行迁移 `041`。041 在固定锁顺序下检查身份授权、策略目标、策略版本、回滚来源和已发布
指针的存量归属；任何冲突都会关闭失败并回滚，不会自动删除、换绑或改写业务数据。

成功后策略动作列为 `varchar(96)`，身份关系和策略目标受同应用组合外键保护，策略版本及其
发布/回滚指针受同策略、同应用组合外键保护；迁移账本为 42 行且最大修订号为 41。
生成的 `update.sql` 将 0.7.3 preflight 与 041 放在同一个显式 PostgreSQL 事务中。

这一段升级的产出是 42 条迁移账本，属于 0.7.x 历史状态。它不是 0.8.x 的标准升级来源：0.8.x 要求的账本条数与结构前提见[安装与升级](Installation-and-upgrade)，不能用本节结果推断更高版本是否可直升。

## 迁移前历史文档

以下页面完整保留迁移前已公开的说明，适用其各自声明的 0.7.3 版本，不作为当前版本的验收证据。当前版本的对应说明见各页在侧边栏中的现行条目。

- [迁移前文档首页](History-073-Home)
- [迁移前版本与兼容性](History-073-Version-and-compatibility)
- [迁移前发布包校验](History-073-Release-package-verification)
- [迁移前安装与升级](History-073-Installation-and-upgrade)
- [迁移前第一次使用](History-073-First-use)
- [迁移前管理员操作](History-073-Administrator-guide)
- [迁移前应用用户操作](History-073-Application-user-guide)
- [迁移前排障](History-073-Troubleshooting)
- [迁移前应用接入](History-073-Application-integration)
- [迁移前 OpenAPI 导入](History-073-OpenAPI-import)
- [迁移前配置参考](History-073-Configuration-reference)
- [迁移前安全加固](History-073-Security-hardening)
- [迁移前备份恢复](History-073-Backup-and-restore)
