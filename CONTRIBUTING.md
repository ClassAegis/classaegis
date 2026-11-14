# 贡献指南(OneClassMesh)

## 仓库地图

项目由 5 个仓库组成(规划详情见总览仓 `PLAN.md` §6):

| 仓库 | 内容 |
|---|---|
| `oneclassmesh` | 总览:README、PLAN(含 ADR)、CONTRIBUTING(本文件) |
| `oneclassmesh-docs` | 架构、**协议规范**、部署手册、API 文档(中英) |
| `oneclassmesh-agent` | 客户端:Android + Windows Agent |
| `oneclassmesh-server` | 内网服务端 + Web 管理台 + 部署编排 |
| `oneclassmesh-cloud` | 私有云端:多校接入、升级分发(M2) |
| `oneclassmesh-mobile` | 手机端:教师/管理员安卓管理 App(M2) |

## 环境要求

| 项 | 要求 | 说明 |
|---|---|---|
| JDK | 17+(server/cloud/agent-android) | Spring Boot 3 / AGP 8 均要求 17 |
| Maven | 3.9+ | server/cloud 构建 |
| Gradle | 8.x | agent-android 构建(AGP 8.x) |
| Node.js | 20+ | web 管理台 |
| Docker + Compose | 最新稳定版 | 本地起 EMQX/MySQL/Redis |

**注意**:JDK 17、Maven、Docker 尚未安装时,请先安装(或让 AI 助手用 winget 装)。

## 分支与提交

- `main` 分支保持可构建;开发分支 `feat/*`、`fix/*`、`docs/*`
- 提交信息遵循 Conventional Commits:`feat: 支持xx` / `fix: 修复xx` / `docs: 补充协议xx`
- **协议变更流程**:先在 `oneclassmesh-docs` 仓发新版协议规范 → 再适配 agent/server → 最后 cloud;禁止代码仓私自偏离协议

## PR 流程

1. Fork 或建分支 → 提交 → PR 到对应仓库
2. 跨仓同步变更按 `docs → agent/server → cloud` 顺序合并
3. PR 描述写清:动机、变更点、验证方式

## 行为准则

- 对新人友好;讨论聚焦问题本身
- 安全问题请勿公开提 Issue,联系维护者私下处理


## 贡献许可与社区规则

原创贡献采用 AGPL-3.0-only；保留既有版权声明，第三方材料继续适用原许可。参见 LICENSE、SECURITY.md 与 CODE_OF_CONDUCT.md。
