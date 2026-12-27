# 项目指南（YantaiApp/.github）

本文件归本仓自由维护，治理同步永不覆盖。组织级治理基线与权限边界请见 [AGENTS.md](AGENTS.md)。

## 仓库职责

- 本仓为 `YantaiApp` 的组织默认社区健康文件仓库（远端为 `YantaiApp/.github`），本地直接使用实体目录 `github.git` 映射，禁止在本地使用 `.github` 目录名或软链接以免被其他工具误识别。
- 根目录维护组织默认社区文档（`CONTRIBUTING.md`、`SECURITY.md`、`SUPPORT.md`、`CODE_OF_CONDUCT.md`），`profile/README.md` 维护组织主页，`.github/ISSUE_TEMPLATE/` 与 `.github/PULL_REQUEST_TEMPLATE.md` 维护全组织默认模板。
- 本仓关闭 GitHub Issues 功能；所有涉及本仓的治理问题、模板调整与规范修订均须先在 `YantaiApp/gov` 建单并通过复核，PR 使用跨仓引用（如 `Refs YantaiApp/gov#1`）。

## 维护约定与验证

- Issue 表单文件保持无数字编号命名（`task.yml`、`bug.yml`、`feature.yml`、`design.yml`、`spike.yml` 与 `config.yml`），且 `type` 字段必须严格对应组织启用的五类原生 Issue Type。
- 提交变更前应核对全部 YAML 与 JSON 语法合法、Markdown 相对链接有效、换行符为 LF，且无残留的旧组织名称或未脱敏凭据。
- 本仓与 `YantaiApp/gov` 同为治理特殊仓，均不自动由 `yantai-writer[bot]` 覆盖同步受管治理文件；若需调整受管基线（`AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 及局部受管配置），须先在 `YantaiApp/gov` 建单评估，再经本仓正式 PR、独立审查与管理员审批后合入。
