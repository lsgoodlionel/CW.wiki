# 小企业财务记账系统(CW)Wiki

面向小微企业、基于《小企业会计准则》的财务记账 Web 系统:复式记账、官方格式报表与六类账簿、合同与税务、审批与费用、RBAC 权限、多租户 SaaS、数据备份与操作日志。

## 当前状态(2026-11-09)

| 项目 | 状态 |
|---|---|
| 最新发布 | [v1.0.8](https://github.com/lsgoodlionel/CW/releases/tag/v1.0.8)(2026-10-14) |
| `main` 最新 | `f9503cd` 手册与 README 同步至 v1.0.8、统一版本号(PR #1,尚未打标签) |
| 当前里程碑 | [M8 v1.0.9 文档同步与质量收口](https://github.com/lsgoodlionel/CW/milestone/8) |
| 最高优先级 | #38 SaaS 下租户内导入备份会清空所有用户/租户/成员(P0) |
| CI | 仅在推送 `main` / 打 `v*` 标签时构建镜像与原生包;PR 暂无检查(#40) |

## 导航

- [[开发历程]]:按阶段整理的完整开发记录(M1–M8)
- [[版本发布记录]]:v1.0.0–v1.0.8 各版本内容
- [[路线图与待办]]:当前待办、优先级与已知限制
- [[文档索引]]:仓库内各文档的用途与位置

## 管理方式

- **Issues**:每项功能、修复或待办一个 Issue。标签 `历史回填` 表示依据 git 历史补建的已完成事项。
- **里程碑**:M1–M7 为已完成阶段,M8 为当前阶段。
- **Project**:[「CW 开发与发布」](https://github.com/users/lsgoodlionel/projects/2)看板,Status 为 待办 / 开发中 / 验收中 / 完成,另有「阶段」「优先级」字段。

## 相关仓库

- 微信小程序:[lsgoodlionel/CW-WX](https://github.com/lsgoodlionel/CW-WX)(共用同一后端,契约见 `docs/SHARED-CONTRACT.md`)
