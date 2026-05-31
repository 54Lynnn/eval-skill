# Skill Evaluator 📊

> 评估一个 OpenClaw skill 的质量、可靠性和可发布性。

基于多框架评估标准（ISO 25010、OpenSSF、启发式规则），自动检查结构并引导人工评估。

[![ClawHub](https://img.shields.io/badge/ClawHub-eval--skill-00A1D6)](https://clawhub.ai/54lynnn/eval-skill)
[![GitHub](https://img.shields.io/badge/GitHub-54Lynnn%2Feval--skill-181717)](https://github.com/54Lynnn/eval-skill)

---

## 📦 安装

```bash
clawhub install eval-skill
```

## 🎯 评估维度

1. **Trigger 准确性** → description 能否精准匹配用户意图
2. **Step 执行完整性** → 每步指令是否清晰、可执行
3. **安全性** → 有没有潜在的误操作风险
4. **依赖完备性** → binaries、API、工具链是否完整声明
5. **用户引导** → 新手能否独立完成工作流

## 🚀 用法

> "帮我评估一下这个 skill"
> "检查这个 skill 能不能发布到 ClawHub"
> "看看我写的 skill 有什么问题"

## 📁 文件

| 路径 | 说明 |
|------|------|
| `SKILL.md` | 评估方法论 + 评分标准 |
| `references/evaluation-protocol.md` | 通用评估协议 |

## 🔗 推荐搭配

配合 [meta-skill-writer](https://clawhub.ai/54lynnn/meta-skill-writer) 使用——先用它写 skill，再用 eval-skill 检查质量。

```bash
clawhub install meta-skill-writer
```

---

## 许可证

MIT
