# anti-sugar-meal-order

一个面向餐饮图片的控糖进食顺序分析 Skill。它识别图片中的菜品、主食、汤饮与可能的烹饪方式，并按照“非淀粉蔬菜 → 蛋白质/脂肪 → 碳水化合物”的顺序输出 Markdown 建议。

## 主要能力

- 识别一张或多张餐饮图片中的食物
- 拆解土豆烧牛肉、豆角焖面等混合菜
- 识别土豆、山药、芋头、莲藕等“隐形主食”
- 提示重复碳水、甜口酱汁、勾芡、甜饮和高油烹饪风险
- 对无法仅凭图片确认的食材或做法标注不确定性
- 使用固定 Markdown 表格输出可执行的进食顺序

## 安装

将本仓库克隆到支持 Agent Skills 的技能目录：

```bash
git clone https://github.com/huangluke89757/anti-sugar-meal-order.git
```

例如：

```text
~/.agents/skills/anti-sugar-meal-order/
```

## 使用示例

上传一张餐饮图片，然后输入：

> 使用 `$anti-sugar-meal-order` 分析这张餐饮图片，按控糖顺序列出食物并提示隐形升糖风险。

## 目录结构

```text
anti-sugar-meal-order/
├── SKILL.md
├── agents/openai.yaml
├── chapters/
├── references/
├── glossary.md
├── patterns.md
└── cheatsheet.md
```

## 医疗说明

本 Skill 提供一般性的饮食顺序与餐食结构建议，不能诊断或治疗糖尿病，也不能替代医生或注册营养师制定的个体化方案。使用胰岛素或促泌剂、处于孕期、患肾病或频繁发生低血糖者，应优先遵循专业医疗建议。

## License

[MIT](LICENSE)

