# YantaiApp 组织默认仓（.github）

本仓为 `YantaiApp` 组织的默认社区健康文件仓库（远端为 `YantaiApp/.github`，本地直接使用实体目录 `github.git` 映射，禁止使用 `.github` 目录名或软链接以免被其他工具误识别），用于集中维护[组织主页](profile/README.md)、[贡献指南](CONTRIBUTING.md)、[安全指南](SECURITY.md)、[获取帮助](SUPPORT.md)、[行为准则](CODE_OF_CONDUCT.md)、五类默认 [Issue 表单](.github/ISSUE_TEMPLATE)和默认 [PR 模板](.github/PULL_REQUEST_TEMPLATE.md)。

本仓关闭 GitHub Issues 功能，不承载任何独立的治理规范或问题单；所有组织治理类 Issue、规范调整与模板改进建议均请统一提交至 [YantaiApp/gov](https://github.com/YantaiApp/gov/issues)，本仓变更通过跨仓引用 `YantaiApp/gov#<编号>` 推进。

消费仓如需自动继承本仓的默认 Issue 表单和 PR 模板，请勿在本仓内创建 `.github/ISSUE_TEMPLATE/` 或 `.github/PULL_REQUEST_TEMPLATE.md`，否则会覆盖组织默认继承。本仓与 `YantaiApp/gov` 同为治理特殊仓，均不自动由 `yantai-writer[bot]` 覆盖同步受管治理文件；若需调整受管基线（`AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 及局部受管配置），须先在 `YantaiApp/gov` 建单评估，再经本仓正式 PR、独立审查与管理员审批后合入（详见 [PROJECT.md](PROJECT.md)）。
