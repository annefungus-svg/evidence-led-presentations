# 高质量汇报 PPT Skill | Evidence-led Presentations

面向中文学术汇报、比赛答辩、商业提案的可复用 Agent Skill。强调证据驱动、真实模板、自然书面表达和逐页验收，减少网页式卡片堆叠及空泛 AI 文案。

## SOP
1. 明确原文档、受众、要求和交付形式。
2. 拆解真实模板的版式和字体，建立内容到版式的对应。
3. 从原文档建立逐页论证：证据 → 判断 → 措施。
4. 保留信息密度和原有语言，必要时精简或拆页。
5. 核对数据范围、出处、时间和论证用途。
6. 按内容选择可视化、模板原有图框和概念配图。
7. 实际渲染，逐页验收，交付可编辑副本。

## 安装与调用
**Codex**（用户级）：
```bash
mkdir -p ~/.agents/skills
git clone https://github.com/annefungus-svg/evidence-led-presentations.git ~/.agents/skills/evidence-led-presentations
```
重新打开 Codex，输入：
> 用 $evidence-led-presentations，基于我提供的原文档和模板制作PPT。

**ChatGPT**：如果账户拥有 Skills 上传功能，下载本仓库 ZIP（Code → Download ZIP），解压检查内容，在 Plugins → Skills → Add 中按界面的上传要求导入 Skill。不同账户与平台的可用功能可能不同。

## 文件说明
- SKILL.md：核心可执行说明。
- case-patterns.md：匿名示例。
- template-and-visuals.md：模板实施与可视化策略。
- delivery-checks.md：交付前检查清单。

公开版不含真实小组成员、原始方案、内部材料或私有链接。示例仅说明方法，不应当作真实统计数据使用。

