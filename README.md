# GPT Image Prompt Crafter

把图像需求整理成生成、参考图合成和编辑提示词，适用于订阅内建 GPT Image，以及用户指定的 OpenAI API、Lt4Net 等服务。它不接管供应商选择，不需要配置凭据，也不自行调用生图。

Skill 名称：`gpt-image-prompt-crafter`；版本：`2.1.1`。原名称 `gpt-image-v2-prompt-crafter` 已更名；仓库 URL 暂保持不变。迁移已有安装时替换旧 Skill 入口，避免两个版本同时触发。

## 使用

- “把这段需求整理成图片提示词，尽量保留原意。”
- “整理这三张参考图的分工，人物以图 1 为准。”
- “帮我写编辑提示，只改衣服颜色，保留其他已批准内容。”
- 实际生成图片时，本 Skill 可辅助复杂需求整理；执行仍遵守当前宿主或用户指定工具。

Quick 使用自然语言，Precision 按需分段；两者不是质量等级。默认保留用户语言，不强制英文、JSON、固定审美或模型身份后缀。

## 文件

- [SKILL.md](SKILL.md)：主指南与入口边界。
- [场景手册](prompts/GPT-Image-Prompt-Handbook.md)：十一类场景的可选提醒与风格、分步写法。
- [能力与入口](prompts/capabilities.md)：截至 2026-10-25 的官方 2.5 参照及验证方法。
- [Quick 示例](examples/quick-social-live.md)、[Precision 示例](examples/precision-saas-hero.md)、[参考图与编辑](examples/reference-edit.md)、[局部替换](examples/local-replace.md)、[多格叙事](examples/multi-panel.md)、[数据信息图](examples/data-infographic.md)。

## 2.1.1 修订

明确原则：审美与设计方向由用户在具体项目中指定，Skill 只帮助写清已选方向，不提供或限定风格；示例中的具体风格均标明为用户提供或改为【】占位。依据对抗性审查：注明案例多来自非 GPT 模型；分步加字、随手拍瑕疵改为仅在明确条件下使用；场景细节移回手册以精简 SKILL.md；保留用户原话中的名称；示例标明用户提供的输入并删去默认柔光；以提问形式补充用户指定的焦点、层级与删减、多参考冲突、透明背景检查及无涂抹时的位置描述；扩充触发描述。

## 2.1 升级

依据公开案例库（歸藏 guizang-s-prompt，130 条）的逐条分析：场景手册新增信息图/数据可视化、字体海报、多格/分镜、图标/系列资产、照片风格化五类；补充参考范围限定、数据映射且不编造、先构图后加字的分步策略、风格规则化表达、可复用模板占位、刻意不完美的真实感，以及视觉标记属入口能力；新增三个示例。这些改动来自案例归纳，案例多数出自非 GPT 模型，对 GPT Image 未经真实生图 A/B 对照验证。

## 2.0 升级

删除模型“激活语句”和半 JSON 精度优越的暗示；精简固定模板；补齐确切文字、参考图分工、编辑保留和针对缺陷的修正。参数与画面意图分离，服务限制留在各自执行层。内建 GPT Image 的具体版本及暴露选项以宿主为准，不把 API 文档当作订阅产品能力承诺。

本仓库提供提示方法，未声称通过对照生图证明优于用户原话或旧版。文档、安装校验与真实生图验收分别报告。

## 许可证

本仓库采用 MIT + NO CLAUDE License (MITNC-1.0)，`SPDX-License-Identifier: LicenseRef-MITNC-1.0`。完整条款见 [LICENSE](LICENSE)，官方文本见 [the-shop/mitnc v1.0](https://github.com/the-shop/mitnc/blob/v1.0/LICENSE)。
