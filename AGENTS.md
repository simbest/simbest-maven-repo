# AGENTS.md · simbest-maven-repo

使用简体中文沟通与撰写文档。本仓为 Simbest 平台公网 / GitHub 不可变 Release Maven 制品仓，消费方式与双轨分工见 [README.md](README.md)。

## 三条铁律（强制红线）

1. **严禁入库 SNAPSHOT（G-01）**：任何 `*-SNAPSHOT` 目录、jar、pom 或元数据文件一律禁止进入 `repository/`；开发联调快照只能发布至本机 `.m2` 或企业 Nexus 3 的 `simbest-snapshots` 仓。
2. **严禁覆写已发布 Release**：所有已提交的 Release 版本（如 `com.simbest.ai:simbest-ai-parent:1.2.14`）均为不可变资产，严禁替换或修改已有版本的 jar、pom、`.md5`、`.sha1`；任何修复或迭代必须递增新版本号发布。
3. **严禁本机绝对路径与敏感信息**：文档、脚本及提交内容中严禁出现个人主目录或 Windows 盘符绝对路径、明文密码、密钥、Token 或硬编码内网测试 IP。

## 操作前检查

- 新增 Release 制品前，确认其为正式不可变版本、已附带校验和（`-DcreateChecksum=true`），且不属于阿里云/Maven Central 可解析的开源依赖。
- 提交前必须执行零 SNAPSHOT 与路径脱敏检查：

```sh
# 1. 验证全仓零 SNAPSHOT（输出必须为空）
find repository -iname '*SNAPSHOT*'

# 2. 按仓库通用敏感路径/失效域名正则自检 README.md AGENTS.md CLAUDE.md
#    确认无个人主目录、Windows 盘符路径、旧版 raw 域名、网页树链接、明文口令或内网测试 IP
```

- Git 默认只读；向本仓提交或推送远端必须获得明确授权。
