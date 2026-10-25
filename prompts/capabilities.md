# 能力与入口

核对日期：2026-10-25。此文件提供适配判断，不替代宿主工具说明或服务验证。

| 入口 | 如何应用本 Skill |
|---|---|
| ChatGPT / Codex 等订阅内建 GPT Image | 交付画面意图、输入图片及必要保留要求给内建工具。只使用实际暴露的参数；不能由订阅名称或图片观感推断后台模型版本，也不要求 API key。 |
| OpenAI 官方 Images / Responses API | 参数独立于提示词设置；使用该接口的当前文档。Responses 的会话与图像工具能力不自动存在于其他入口。 |
| Lt4Net 等用户指定服务 | 使用该服务执行层已经验证的路径。代理接受参数、回显模型名不证明参数语义或后台身份。服务限制不能推广为官方模型限制。 |

## 官方 2.5 参考

- `gpt-image-2.5-flare` 偏速度，`gpt-image-2.5-sunburst` 偏质量和编辑精度。两者支持生成、编辑和透明背景。已有指定模型时沿用它，不为了套用此指南擅自切换。
- API 质量支持 auto、low、medium、high、xhigh、max。更高档位不保证每个提示都更好；不能将“high quality”字样视为设置了 quality 参数。
- 自定义尺寸：边长为 16 的倍数，单边不超过 3840，长短边比不超过 3:1，总像素 655,360–8,294,400；超过 2560×1440 的总像素数为实验性。内建入口未暴露精确尺寸时，不编造对应参数或承诺精确输出。
- 透明输出需要入口支持及适合的格式；官方 API 使用 transparent 配合 PNG/WebP。提示词中描述透明意图仍有帮助，但不能代替真实 alpha 检查。
- 文本准确性、精确布局、身份保持及连续编辑仍需验收。参考图、多轮编辑等并非全部是 2.5 首次新增的能力。

Lt4Net 的当前尺寸、蒙版、质量参数及批量支持，查询其执行 Skill 或最近的验证记录；本指南不复制其限制，避免跨入口误用及版本漂移。

## 来源与升级验证

- [官方图片提示指南](https://developers.openai.com/api/docs/guides/image-prompting)
- [生成与编辑指南](https://developers.openai.com/api/docs/guides/image-generation)
- [Flare](https://developers.openai.com/api/docs/models/gpt-image-2.5-flare)
- [Sunburst](https://developers.openai.com/api/docs/models/gpt-image-2.5-sunburst)

上述结论是文档依据，不是本仓库的生图基准。要验证提示方法收益，可在用户授权的同一入口下比较原始需求、旧提示及新提示，保持可控的模型、尺寸、质量和参考图相同；按任务检查遵循度、文字、保留情况与视觉效果，必要时重复样本。不能将单张成功图或文档校验称为稳定提升，也不能为了比较而自动增加付费调用。
