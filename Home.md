# 小企业财务记账系统(CW)Wiki

面向小微企业、基于《小企业会计准则》的财务记账 Web 系统:复式记账、官方格式报表与六类账簿、合同与税务、审批与费用、RBAC 权限、多租户 SaaS、数据备份与操作日志。

## 当前状态(2026-11-10)

| 项目 | 状态 |
|---|---|
| 最新发布 | [v1.0.10](https://github.com/lsgoodlionel/CW/releases/tag/v1.0.10)(2026-11-10):Node.js 24 与后端依赖升级 |
| `main` 最新 | `7e3124e` 版本号升至 1.0.10(即 v1.0.10 标签) |
| 里程碑 | M1–M8 全部完成;暂无进行中的里程碑 |
| 待办 | 仅剩两条已知限制(#43、#44),见 [[路线图与待办]] |
| CI | `ci.yml`:每个 PR 与推送 `main` 运行版本号一致性、后端测试、API 冒烟(PostgreSQL)、前端构建、镜像构建,均为 `main` 必需检查;打标签发布镜像与三平台安装包 |

## 导航

- [[开发历程]]:按阶段整理的完整开发记录(M1–M8)
- [[版本发布记录]]:v1.0.0–v1.0.10 各版本内容
- [[路线图与待办]]:当前待办、优先级与已知限制
- [[文档索引]]:仓库内各文档的用途与位置

## 管理方式

- **Issues**:每项功能、修复或待办一个 Issue。标签 `历史回填` 表示依据 git 历史补建的已完成事项。
- **里程碑**:M1–M7 为已完成阶段,M8 为当前阶段。
- **Project**:[「CW 开发与发布」](https://github.com/users/lsgoodlionel/projects/2),Status 为 待办 / 开发中 / 验收中 / 完成,另有「阶段」「优先级」字段。两个视图:
  - [执行看板](https://github.com/users/lsgoodlionel/projects/2/views/2):按 Status 分列,只显示近 14 天有变动、且非「历史回填」的事项,用于跟踪正在推进的工作。
  - [全部事项](https://github.com/users/lsgoodlionel/projects/2/views/1):全部 Issue 与 PR 的表格,含里程碑与更新时间。
  - 状态同步(GitHub Actions `project-sync.yml`,使用仓库密钥 `PROJECT_TOKEN`):Issue 新建 → 待办(按 P0/P1/P2 标签填优先级);指派 / 重新打开 → 开发中;PR 新建 → PR 与其 `Closes` 的 Issue 设为验收中(草稿为开发中);PR 合并、Issue 关闭 → 完成;PR 未合并即关闭 → 从看板归档,关联 Issue 退回开发中。也可在 Actions 中手动运行并指定编号重新同步。规则与令牌配置见 `docs/DEVELOPMENT.md`。

## 相关仓库

- 微信小程序:[lsgoodlionel/CW-WX](https://github.com/lsgoodlionel/CW-WX)(共用同一后端,契约见 `docs/SHARED-CONTRACT.md`)
