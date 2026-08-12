# PRD Project Writer · Team Safe

一套可供 AI IDE、智能体（Agent）及支持自定义指令的工作环境使用的通用 PRD 编写能力包，用于把已授权的项目资料整理为精简、可评审的模块级、项目级或立项型 PRD。

仓库采用 Codex Skill 目录结构组织，但方法、模板和参考资料不依赖单一产品。除 Codex 外，也可接入支持自定义 Skill、Rules、Agent Instructions 或项目级上下文的 IDE 与 Agent；具体加载和调用方式以所用工具的机制为准。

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

## 接入方式

### Codex

将 `prd-project-writer-team-safe` 目录复制到 Codex Skills 目录：

```bash
${CODEX_HOME:-$HOME/.codex}/skills/prd-project-writer-team-safe
```

安装后可通过 `$prd-project-writer-team-team-safe` 显式调用。

### 其他 AI IDE 或 Agent

若所用工具支持自定义 Skill、Rules、Agent Instructions 或项目级上下文，可按其要求接入：

1. 将 `SKILL.md` 作为主指令文件；
2. 保留 `references/`、`assets/`、`agents/` 的相对目录关系；
3. 在工具的规则目录、Agent 配置或项目上下文中加载主指令；
4. 若工具不支持自动读取引用文件，可按 `SKILL.md` 中的路由说明手动提供对应参考资料。

不同工具的目录规范和触发语法可能不同，本仓库不保证未经适配即可直接安装。

## 使用示例

通用调用方式：

```text
请使用 PRD Project Writer，基于当前提供的项目背景、会议结论和现有流程，整理一份可用于产研评审的项目级 PRD。资料不足的部分请列为待确认，不要补猜。
```

在支持 Skill 名称调用的环境中，也可显式指定 `$prd-project-writer-team-safe`。

## 安全边界

本仓库只托管经过脱敏审查的通用写作方法、模板和虚构示例。请勿提交：

- 真实项目名称、客户信息或账号；
- 内部系统地址、接口密钥和数据样本；
- 未公开的业务公式、资金规则、权限关系或系统映射；
- 使用本 Skill 生成的真实项目 PRD 或中间产物。

如需为团队扩展示例，应使用无法对应真实公司的虚构业务，并在发布前重新进行敏感内容扫描。

## 适用范围

适用于多模块、跨角色、跨系统的复杂业务项目，也适用于对旧 PRD 进行结构重写。单页面普通交互、纯 UI、接口文档、技术方案、测试用例或编码任务清单不属于本 Skill 的主要用途。
