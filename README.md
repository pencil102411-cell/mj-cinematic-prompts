> **本仓库已并入 [mj-v9-prompts](https://github.com/pencil102411-cell/mj-v9-prompts)，不再单独更新。**
> 新的安装和更新方法见新仓库的 README。这里保留旧版本供查阅，已设为只读归档。

# mj-cinematic-prompts · MJ V9 场景图与分镜单帧

给 Claude Code 和 Codex 用的 skill：为 Midjourney V9 写场景图和分镜单帧的提示词。题材通用，画幅 16:9 或 21:9、清晰或胶片颗粒由你选。

## 能做什么

- **场景图**：先建场景设定表（空间形状、四面各有什么、主光、颜色），出无人主图，再从主图换角度、换光线。
- **分镜单帧**：每个镜头一张图，停在动作发生前的那一刻，可以直接当视频首帧。不做多格分镜板。
- **两种出图方式**：纯文字；已经在 MJ 里开了情绪板或个性化（P）时，写精简版。
- **去油去脏**：避开进视频后会闪、会发油发脏的写法。
- **反复修改**：改设定表里的值、清掉旧词，不往后追加。

只写提示词，不替你提交生成，不处理图片。角色资产卡用 [mj-character-card](https://github.com/pencil102411-cell/mj-character-card)。

## 安装

把整个仓库放进 skills 目录：

```powershell
git clone https://github.com/pencil102411-cell/mj-cinematic-prompts.git "$env:USERPROFILE\.claude\skills\mj-cinematic-prompts"
```

Codex 换成 `$env:USERPROFILE\.codex\skills\mj-cinematic-prompts`。已经装过旧版的，先备份自己的改动再更新。

## 使用示例

- “用 MJ 出一个老城区裁缝铺的空场景，午后，16:9，纯文字。”
- “这张主图选定了，给我反打角度和夜晚版。”
- “把这段剧情拆成分镜，每镜一张，21:9，我开着情绪板。”
- “把角色卡里的女主放进这个场景，中景。”

## 目录

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 流程、画幅、交付检查、返修表 |
| `references/scene-images.md` | 场景设定表、主图、换角度、换光线、视频背景 |
| `references/storyboard-frames.md` | 分镜单帧、景别、朝向、连续镜头、人物进场景 |
| `references/light-and-texture.md` | 光线写法、去油去脏替换表 |
| `references/mj-v9-parameters.md` | V9 参数、P 码、Edit Model |
| `references/examples.md` | 示例提示词 |

## 来源和验证边界

- 去油去脏、视频首帧、仙侠奇观来自本 skill 旧版的实战积累，旧版针对 V8.2。
- 词序来自博主“影核”的 V9 角色卡实测，搬到场景上是推断，官方文档没提。
- `--raw` 和胶片颗粒在一个室内场景上做过同种子对比：`--raw` 没有明显区别；颗粒区别明显，真实感更强，但有的画面会变糊，所以改成由用户选。
- 参考了这些项目的方法，没有复制原文：[mj-asset-master](https://github.com/BCFeng0306/mj-asset-master)（编辑时场景图放第一张、三层空间）、[midjourney-realism](https://github.com/jessemetcalfe/midjourney-realism)（细节跟着景别走、V9 参数）、[short-drama-director](https://github.com/UncleWang2088/short-drama-director)（同场景多种光线、视频背景留空）、[midjourney-wuxia-environments](https://github.com/2053197099/midjourney-wuxia-environments)（大场景先写地形）、[ai-visual-director](https://github.com/jijiutong/ai-visual-director)（按四面锁定场景）、[midjourney-prompt-assistant](https://github.com/leolx0623-art/midjourney-prompt-assistant)（一镜一个功能、停在动作前）。
- 分镜和 Edit Model 的写法还没有完成 V9 出图验证，`--stylize` 是起步值。
