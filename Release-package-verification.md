# 发布包校验

先从[最新正式版](https://github.com/supdger/sand-iam/releases/latest)选择 Release 附件中的完整 `sand-iam-<版本>.zip`。GitHub Source code archive 不作为安装包。核对该 Release 的版本、源码来源、SHA-256 和实际提供的校验材料，再上传到宿主插件仓库。

## 正式版的下载校验

正式版使用 SandPackage 安装清单（v1 manifest）与 SHA-256 校验；是否附带包外签名以该版本 Release 实际提供的附件为准，截至 0.8.4 未提供。摘要随每个版本变化，请始终以该版本 Release 页公布的 `SHA256SUMS` 和 `manifest.json` 为准，不要沿用其他版本或本页抄录的固定值。

1. 打开 [Releases/latest](https://github.com/supdger/sand-iam/releases/latest)，确认标签、版本号与你要安装的版本一致，并记录该标签对应的源码 commit。
2. 下载该 Release 的三个附件：完整安装包 `sand-iam-<版本>.zip`、`SHA256SUMS`、`manifest.json`。GitHub 自动生成的 Source code archive 不是安装包。
3. 在本地计算 ZIP 的 SHA-256，与 `SHA256SUMS` 中同名条目逐字符比对：

   ```sh
   shasum -a 256 sand-iam-<版本>.zip
   # 或
   sha256sum -c SHA256SUMS
   ```

4. 比对 `manifest.json` 中记录的包名、字节数、条目数与包摘要，确认与实际下载的 ZIP 一致。
5. 任一项不一致时停止，不要上传到宿主插件仓库。

也可用 GitHub CLI 直接取得当前最新版本公布的摘要，避免人工抄录：

```sh
gh release download --repo supdger/sand-iam -p 'sand-iam-*.zip' -p SHA256SUMS -p manifest.json
sha256sum -c SHA256SUMS
```

核对结果只证明收到的字节与发布方公布的摘要一致，不证明目标宿主安装或业务验收完成。

有包外签名要求的环境不能把 SHA-256 当作签名，须按自身部署要求取得相应可信材料。本页下方保留历史候选的签名契约，仅在所取包确实提供这些材料时适用，不用于宣称当前正式包已签名。

## 历史候选的签名契约

SandIAM 的正式候选交付应同时提供四个彼此独立的文件：

- `sand-iam-<version>-release-unsigned.zip`：完整安装包；
- `manifest.json`：逐文件 SHA-256、包摘要、源码 commit、`sand-iam/` tree object 与可复现构建结果；
- `sand-iam.release-attestation.json`：独立审核者对 ZIP 和 manifest 的 Ed25519 签名证明；
- `sand-iam-ed25519.pub`：通过项目官网、代码托管平台或另一条可信渠道公布的原始公钥。

只有 ZIP 没有签名证明，或签名证明附带了无法从可信渠道核对的公钥，都不能证明来源。
不要使用从尚未验证的 ZIP 中解出的脚本来验证同一个 ZIP；应从可信源码 revision、正式发布页
或组织内受控工具库分别取得并核对摘要的三份输入：`release/tools/verify-release-bundle.php`、
`release/tools/release-bundle-attestation.php` 和 `release/tools/package-payload-policy.php`。三者的可信来源
revision/摘要边界独立于待验 ZIP；少任一份、或只信任同下载目录/ZIP 内的副本，都不能构成验证基础。

## 校验命令

PHP 必须提供 `zip` 和 `sodium` 扩展。以下命令适用于 POSIX shell（Linux/macOS），工作目录为从独立可信来源取得的 SandIAM 验证工具目录，且其中包含 `release/tools/`。Windows 可用 PowerShell 执行同一 PHP 程序，但须改成 PowerShell 的多行续写规则或单行命令。四个待校验文件应放在工具源码目录之外：

```sh
php release/tools/verify-release-bundle.php \
  --artifact-manifest=/downloads/manifest.json \
  --archive=/downloads/sand-iam-0.7.3-release-unsigned.zip \
  --attestation=/downloads/sand-iam.release-attestation.json \
  --public-key=/trusted-keys/sand-iam-ed25519.pub
```

命令中的 `release/tools/...` 表示从可信源码 revision 取得的验证工具；`/downloads/...` 和
`/trusted-keys/...` 是发布时必须填写的参数占位，须替换为分别从独立可信渠道取得的候选文件和公钥。
它们不是安装包内路径，也不是任何固定机器路径。

验证器会同时检查：

1. 公钥、签名和证明文件的 schema；
2. 证明中的 manifest SHA-256 与本地 manifest 完全一致；
3. 发布工件 manifest（schema 版本 v8，不同于上文 SandPackage 安装清单的 v1）同时包含干净源码 commit、`sand-iam/` tree object 和 `release-build-contract.json` 摘要；它必须声明两套独立 Git-blob source stage 均已逐文件匹配该 commit，明确声明正常包排除历史 recovery descriptor，且签名证明完整覆盖这些来源与载荷身份；
4. ZIP 的文件名、字节数、SHA-256 和条目数与 manifest 完全一致；
5. ZIP 内每个文件的 SHA-256、大小、路径安全性以及无符号链接、无重复条目；
6. `LICENSE`、CycloneDX SBOM、第三方许可、安全与贡献说明齐全；
7. 安装包不包含测试和 spec 材料。

成功时命令以状态码 `0` 结束并输出 ZIP 摘要和条目数。任何文件被替换、增加字节、重打包，
或 manifest、签名、公钥不匹配时都会以非零状态码拒绝；不要绕过失败继续安装。

签名者如果在同目录 no-replace 发布的 `link`、权限或目录 fsync 阶段失败，会仅按自身记录的
dev/inode 清理 final/temp，并尽力 fsync 目录；不会删除同名的其他文件。非零退出时该输出名不能
作为发布物使用。特别是 `cannot safely clean failed attestation publication` 表示目录持久化结果
未能确认：隔离该目录，使用上述三份可信输入重新验证，并从新的候选重新生成证明。

## 公钥核对

公钥文件是严格 base64 编码的 32 字节 Ed25519 公钥。首次使用前，应从至少一条独立可信渠道
核对发布方公布的公钥指纹；更换公钥时应先确认轮换公告和生效版本。聊天消息、同一个下载目录
或压缩包内自带的未知公钥不构成独立可信来源。

校验通过只证明收到的字节与审核者签署的候选一致，不证明该候选已经在你的 SandAdmin、
PostgreSQL、身份提供方或业务系统中完成安装和兼容性验证。安装前仍应备份，并按
[安装与升级](Installation-and-upgrade)在隔离环境完成对应版本的生命周期验证。

---

[文档首页](Home) · [排障](Troubleshooting)

详细操作文档统一维护在本 Wiki；离线使用前请取得与所用版本匹配的副本。
