# 仓库协作规范

## 项目定位

本仓库是 `go-sdk/app` 以及其整合的 `core`、`database` 和 `server` 的简易应用模板，提供
Proto 驱动的用户、角色、权限 API，以及额外的文件上传和头像替换 HTTP 接口。

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 设计约束

- 普通业务接口以 `proto/` 为唯一协议来源，通过 gRPC Gateway 暴露 HTTP API。
- 标识、元数据和分页统一复用 `server.common`，应用只维护自身的业务消息和错误码。
- 只有 multipart 上传、文件下载等不适合 Proto JSON 映射的接口使用
  `app.RegisterRoute`，实现统一放在 `internal/httpapi`。
- 新增受保护的 RPC 必须声明 `(server.options.method).permissions`；匿名 RPC 必须显式声明
  `skip_auth`。
- 密码、Token 等敏感字段必须使用 `(server.options.field).sensitive` 或为整个方法设置
  `skip_log`，不得写入日志。
- 应用入口只负责导入业务注册包、所需数据库驱动并调用 `app.Main`。
- 迁移统一放在 `internal/migration`，通过 `app.RegisterMigration` 登记，ID 遵循
  `YYYYMMDD_HHMMSS_NN_description`。
- 业务代码统一使用 `dbx.DB`、`dbx.OnConflict` 和 `dbx.Is*`，不直接导入 GORM。
- 每个迁移文件直接调用一次 `app.RegisterMigration`，已发布迁移文件不得重命名。
- 每个 Model 独立一个文件，数据库查询和写入封装在 `internal/model`，Service 只实现业务接口。
- 模型主键使用 `core/seq` 生成，并复用 `dbx.Metadata` 的审计字段和软删除行为。
- 文件只在配置的存储根目录内按随机名称保存，数据库不保存文件内容或绝对路径。
- 业务错误使用 Proto 枚举定义稳定错误码，并通过 `standard.Err*` 和嵌入式 TOML 文案返回。
- 不提交 `.env`、真实 DSN、JWT 密钥、管理员密码或其他秘密。

## 代码规范

- 注释和维护文档使用简体中文，只说明最终设计意图和关键约束。
- 错误创建和包装优先使用 `core/errx`；日志和错误文本遵循现有英文风格。
- 非空结构体字面量的字段各占一行；`WithErrorCode` 与基础错误保持在同一行。
- 修改 Proto 后，获准生成并整理依赖时使用 `make generate`。它会移除 `gen/`、替换 `pb/` 和 `openapi/` 并整理 `pb` 依赖。获准提交时一并包含对应生成结果。

## 验证边界

- 仅格式化改动文件。确认可离线执行后，在根模块和 `pb/` 分别用 `golangci-lint run --timeout 5m` 检查，按需用 `go build -mod=readonly ./...` 纯编译。
- `make lint` 会整理两个模块的依赖，`make build` 会写入 `bin/`。仅在获准整理依赖或生成制品时使用对应目标。
- 未经明确授权，不运行单元、集成、端到端或冒烟测试，不启动应用或 PostgreSQL。
- 编译和 Compose 配置解析不代表数据库迁移、鉴权、网络或文件持久化已经过运行时验证。
