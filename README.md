# reduce-ai-flavor-zh · 中文写作降 AI 味

这个写作技能可以在 Codex 和 Claude 中使用，适合处理中文稿件里的这些问题：

- 大词空话（颠覆 / 赋能 / 底层逻辑）
- 被动句过多、主语模糊
- 逗号制造的「诗化停顿」
- 公式化的平行排比结构
- 替读者下心理判断（"你一定想过……"）
- 一句话一段的散文腔
- 没有证据支撑的宏大结论
- 对着虚空观众广播的语气
- 名词化（对 X 进行分析 / 实现速度的提升）、概念名词链（用户增长策略优化方案）
- 长定语前置（那个由…历时…旨在…的系统）
- 段落主语东一个西一个、缺乏话题焦点
- 跟动词名词打架的冗余修饰语（大声喧哗 / 洁白的雪）
- 烧信任的夸张失信（提升十倍 / 彻底颠覆）

同时也防止**矫枉过正**改出另一种 AI 味——句句短促紧绷、虚词挤光、像在台上抖包袱的「专栏腔」（原则 11 + 第 9 轮反向校验），并区分该删的怯懦限定词（有点 / 算是）和该留的口语缓冲词（其实 / 当然了）。

核心元原则是**改写，而非删除**——去掉味道，不去掉内容。每一处 AI 味都改写成具体行动、真实主语、人话表达，而不是直接删掉留下逻辑空洞。

## 适用场景

- 基于视频转写 / 会议纪要 / 访谈素材写文章（AI 味最高风险的来源）
- 改写 AI 生成的初稿
- 口播脚本转可读文章
- 润色营销 / 产品 / 技术博客、公众号、Newsletter

## 安装

[下载技能 ZIP 包](https://github.com/xiaoqing-dev/reduce-ai-flavor-zh/releases/latest/download/reduce-ai-flavor-zh.zip)

### Codex

把下面这句话发给 Codex：

> 请帮我安装这个中文写作技能：https://github.com/xiaoqing-dev/reduce-ai-flavor-zh/tree/main/skills/reduce-ai-flavor-zh

### Claude Code

把 `skills/reduce-ai-flavor-zh/` 复制到你的 skills 目录：

```bash
# 个人级（所有项目可用）
mkdir -p ~/.claude/skills
cp -r skills/reduce-ai-flavor-zh ~/.claude/skills/

# 或项目级（只在当前项目可用）
mkdir -p .claude/skills
cp -r skills/reduce-ai-flavor-zh .claude/skills/
```

### Claude.ai / Claude 桌面版

在技能设置中上传上面的 ZIP 包即可。

## 使用

安装后无需显式调用。当你说「润色」「改一下」「让这篇文章更自然」「去 AI 味」「写得更口语化」「减少翻译腔」时，Claude 会自动应用这个 skill。

## License

MIT
