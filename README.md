# PRD Project Writer · Team Safe

一套面向 Codex / ChatGPT Work 的通用 PRD 编写 Skill，用于把已授权的项目资料整理为精简、可评审的模块级、项目级或立项型 PRD。

## 核心能力

- 从项目全貌下钻到核心模块，避免从页面和字段直接起稿。
- 资料不足时主动降级为“方案草案 / 待确认版”，不补猜业务事实。
- 按功能位置组织模块需求明细，减少逐条台账带来的阅读负担。
- 区分项目完成口径与上线后效果指标。
- 按需检查异构平台一致性、金融业务风险、合规评审和指标定义。
- 内置通用模板与虚构示例，不包含特定公司的项目规则。

## 目录结构

```text
prd-project-writer-team-safe/
├── SKILL.md
├── agents/
├── assets/
└── references/
```

## 安装

将 `prd-project-writer-team-safe` 目录复制到 Codex Skills 目录：

```bash
${CODEX_HOME:-$HOME/.codex}/skills/prd-project-writer-team-safe
```

安装后可通过 `$prd-project-writer-team-safe` 显式调用。

## 使用示例

```text
使用 $prd-project-writer-team-safe，基于当前提供的项目背景、会议结论和现有流程，整理一份可用于产研评审的项目级 PRD。资料不足的部分请列为待确认，不要补猜。
```

## 安全边界

本仓库只托管经过脱敏审查的通用写作方法、模板和虚构示例。请勿提交：

- 真实项目名称、客户信息或账号；
- 内部系统地址、接口密钥和数据样本；
- 未公开的业务公式、资金规则、权限关系或系统映射；
- 使用本 Skill 生成的真实项目 PRD 或中间产物。

如需为团队扩展示例，应使用无法对应真实公司的虚构业务，并在发布前重新进行敏感内容扫描。

## 适用范围

适用于多模块、跨角色、跨系统的复杂业务项目，也适用于对旧 PRD 进行结构重写。单页面普通交互、纯 UI、接口文档、技术方案、测试用例或编码任务清单不属于本 Skill 的主要用途。
