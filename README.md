# Rules

<p align="center">
  <strong>Cursor Rules 备份与版本库</strong><br/>
  与 <a href="https://github.com/ZDS111169/skills">ZDS111169/skills</a> 配套使用；本仓只存 Rule，不存 Skill。
</p>

<p align="center">
  <a href="#toc-catalog">已收录</a> ·
  <a href="#toc-companion">与 Skills 配套</a> ·
  <a href="#toc-install">安装</a> ·
  <a href="#toc-usage">怎么用</a> ·
  <a href="#toc-contribute">贡献</a>
</p>

---

## 这是什么

Cursor **Rules** 是常驻或按 glob 注入的短指令（`.mdc` / User Rules），用来约束 Agent 行为。本仓库是这些规则的 **Git 备份与同步源**，结构仿 skills 仓：一份总 README + 分类目录。

仓库：[`ZDS111169/rules`](https://github.com/ZDS111169/rules)（公开）  
姊妹仓（Skills）：`ZDS111169/skills`

> **重要声明（请先读）**  
> 1. **Rules 与 Skills 分仓**：本仓不含 `SKILL.md`；流程型能力在 skills 仓。  
> 2. **拷回本机后才生效**：Git 里的文件不会自动变成 Cursor 规则。  
> 3. **配套表见下文「与 Skills 配套」**——改一边时请核对另一边 README 是否同步声明。

---

<h2 id="toc-catalog">已收录</h2>

### User Rules（Cursor Settings）

| 文件 | 一句话 |
| --- | --- |
| `user/01-shougong-zijian.md` | 收工自检 |
| `user/02-batch-family.md` | 整族批量改口令（配合 batch-family skill） |
| `user/03-git-network-product.md` | Git / 代理 / 通序品牌 / 分仓 |
| `user/04-context-half-new-chat.md` | 不要贴进 User Rules；全文只在 `context-half-new-chat.mdc` |

### 全局 `.mdc`（`~/.cursor/rules/`）

| 文件 | 一句话 |
| --- | --- |
| `cursor-global/common-rules.mdc` | 常驻短约束（alwaysApply）；长步骤在技能里 |
| `cursor-global/context-half-new-chat.mdc` | 半满新开（alwaysApply） |
| `cursor-global/collaboration-standards.mdc` | 协作规范 |
| `cursor-global/code-quality-dry-standards.mdc` | DRY |
| `cursor-global/project-initialization.mdc` | 项目初始化 |
| `cursor-global/project-management-practices.mdc` | 项目管理 |
| `cursor-global/rule-file-management.mdc` | 规则文件管理 |
| `cursor-global/detailed-guides.mdc` | 详细指南 |

### 项目规则

| 路径 | 产品 |
| --- | --- |
| `projects/mes-workbench/mes-dev-charter.mdc` | 澄序 MES |
| `projects/erp-workbench/erp-fixed-ports.mdc` | 通序 ERP 固定端口 |
| `projects/erp-workbench/mature-enterprise-first.mdc` | 成熟企业方案优先 |

```text
.
├── README.md
├── user/
├── cursor-global/
└── projects/
    ├── mes-workbench/
    └── erp-workbench/
```

---

<h2 id="toc-companion">与 Skills 配套（重要）</h2>

| Rule | 配套 Skill（在 skills 仓） | 说明 |
| --- | --- | --- |
| `cursor-global/context-half-new-chat.mdc` | **session-handoff** | 半满只留这一份常驻规则；步骤在技能里。不要再贴 `user/04` |
| `user/02-batch-family.md` | **batch-family** | Rule 定口令边界；Skill 执行整族改 |
| `user/01-shougong-zijian.md` | **change-test-md**（可选） | 收工自检后出测试单 |
| `projects/mes-workbench/*` | night-self-check / change-test-md / session-handoff | 在 MES 仓工作时叠加 |
| `projects/erp-workbench/*` | 同上（端口铁律等） | 在 ERP 仓工作时叠加 |

Skills 仓 README 有对称声明。两边改配套关系时，**两份 README 都要改**。

---

<h2 id="toc-install">安装</h2>

### 方式 A · 克隆后拷贝

```bash
git clone https://github.com/ZDS111169/rules.git
```

| 本仓路径 | 拷到 |
| --- | --- |
| `cursor-global/*.mdc` | `%USERPROFILE%\.cursor\rules\` |
| `user/01`–`03` | Cursor Settings → Rules → User Rules（手工对照粘贴） |
| `user/04-context-half-new-chat.md` | 不要粘贴。半满以 `cursor-global/context-half-new-chat.mdc` 为准 |
| `projects/mes-workbench/*` | `mes-workbench/.cursor/rules/` |
| `projects/erp-workbench/*` | `erp-workbench/.cursor/rules/` |

### 方式 B · 已在本机改规则后回写 Git

改完本机规则 → 覆盖进本仓对应目录 → `git add` / `commit` / `push`。

---

<h2 id="toc-usage">怎么用</h2>

| 场景 | 做法 |
| --- | --- |
| 日常约束 | 依赖已安装的 User Rules + `.mdc`，无需每句点名 |
| 半满要新开 | Rule 提醒 → 说「会话交接」走 **session-handoff**（skills 仓） |
| 整族改 | 说「批量改」→ **batch-family** |
| 出测试单 | 说「生成测试md」等口令 → **change-test-md**（适用范围含 ERP/MES 等，但触发词不含产品名） |

---

<h2 id="toc-contribute">自己加一个</h2>

1. 在对应子目录新增 `.mdc` 或 `user/*.md`  
2. 更新本 README「已收录」与「与 Skills 配套」  
3. 若涉及 Skill，同步改 [skills README](https://github.com/ZDS111169/skills)  
4. 自行 commit / push  

---

## 更新日志

### 2026-12-12

- `common-rules.mdc` 收到常驻短约束：不预读其它规则、不生成规则文件、不在回复里罗列规则名
- 半满全文只留 `context-half-new-chat.mdc`；`user/04` 改为不要贴进 User Rules，避免注入两遍

### 2026-12-11

- 从 skills 仓拆出独立 Rules 库  
- 收录 User Rules、全局 `.mdc`、MES/ERP 项目规则  
- 声明与 session-handoff / batch-family / change-test-md 的配套关系
- `context-half-new-chat`：50%–70%（约 60%）写交接提醒；超过 70% 必须特别提醒新开
- `context-half-new-chat`：低于 50% 不出收工块；以 session-handoff 用户级 hook 的「[上下文提醒]」为准（Agent 看不到百分比）
- `context-half-new-chat`：提醒前的进度与结论写入交接 md；新窗口读 md 续做，不重新推演  

---

<p align="center">
  <sub>与 ZDS111169/skills 配套 · 欢迎对照更新两边 README</sub>
</p>
