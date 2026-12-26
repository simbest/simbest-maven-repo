# simbest-maven-repo

`simbest-maven-repo` 是 Simbest 平台面向公网 / GitHub 的**不可变 Release Maven 制品镜像仓**，用于托管平台 Release 构件（当前 `com.simbest.ai:*` 已发布至 **`1.2.14`**，共 43 个制品，`simbest-ai-parent:1.2.14` 固定 Spring Boot `4.1.0`）以及历史第三方闭源依赖。

协作规范与三条铁律见 [AGENTS.md](AGENTS.md)（Claude Code 入口见 [CLAUDE.md](CLAUDE.md)）。

## G-01 全仓零 SNAPSHOT 不可变 Release

- 本仓严格执行 **G-01 零 SNAPSHOT 门禁**：仓内 `repository/` 仅允许存放**不可变 Release 制品**（当前实测 `SNAPSHOT` 制品数为 **0**）。
- 已发布的 Release 版本（例如 `1.2.14`）视为不可变资产，严禁原地覆盖；任何变更必须递增新版本号发布。

## 与企业 Nexus 3 的双轨分工

| 制品库 | 定位 | 允许内容 | 典型消费场景 |
| --- | --- | --- | --- |
| **`simbest-maven-repo`**（本仓，GitHub raw） | 公网 / 离线镜像不可变 Release 仓 | `com.simbest.ai:*` 不可变 Release、历史第三方闭源 jar/pom（**零 SNAPSHOT**） | 正式轨构建、CI/容器构建、外网开发者、离线介质准备 |
| **企业 Nexus 3**（内网主私服） | 内网研发与制品主库（`simbest-releases` / `simbest-snapshots` / `simbest-public-group` / `simbest-npm-hosted` / `simbest-npm-group`） | Release + 开发联调 **SNAPSHOT** + `@simbest/*` 前端 npm 私包 | 内网开发联调、底座快照验证、共享前端包发布 |

> 公有开源依赖一律走阿里云 Maven 或中央仓库，严禁入库本仓。

## 标准消费配置

在消费方 `pom.xml` 中声明（使用 `raw.githubusercontent.com`，且强制关闭快照）：

```xml
<repositories>
    <repository>
        <id>simbest-public</id>
        <url>https://raw.githubusercontent.com/simbest/simbest-maven-repo/master/repository/</url>
        <releases>
            <enabled>true</enabled>
        </releases>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
</repositories>
```

> 提示：若全局 Maven `settings.xml` 配置了 `<mirrorOf>*</mirrorOf>`，会导致该仓被镜像劫持；消费方应使用项目级 `settings-simbest.xml` 将仓 ID 排除（如 `<mirrorOf>*,!simbest-public</mirrorOf>`，若 pom 中使用 `simbest-github-mvn` 则一并排除 `!simbest-github-mvn`）。

## 入库新 Release 制品（通用示例）

仅限已确认不可变的 Release 制品，路径一律使用占位符或环境变量，严禁写入本机绝对路径或内网 IP：

```sh
mvn install:install-file \
  -DgroupId=<groupId> \
  -DartifactId=<artifactId> \
  -Dversion=<release-version> \
  -Dfile=<本地制品jar路径> \
  -Dpackaging=jar \
  -DgeneratePom=true \
  -DlocalRepositoryPath=<本仓克隆目录>/repository \
  -DcreateChecksum=true
```

如需从企业 Nexus 3 镜像第三方闭源 Release 制品，可通过环境变量 `NEXUS_BASE_URL` 注入私服地址后运行 `mirror-artifacts.ps1`（凭据不得写入脚本或仓库）。

## 完整性自检

```sh
# 1. 验证全仓零 SNAPSHOT（输出必须为空）
find repository -iname '*SNAPSHOT*'

# 2. 核对当前 1.2.14 平台 Release 数量
find repository/com/simbest/ai -maxdepth 3 -type d -name '1.2.14' | wc -l
```
