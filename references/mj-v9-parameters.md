# V9 参数

核对日期：2026-12-28。官方没有找到单独的 V9 提示词指南，只有通用写法和功能说明。官方文档页拒绝自动抓取，下面的官方内容来自搜索摘要和第三方整理，标了来源。遇到报错或用户问最新功能，以 MJ 网页上看到的为准。

V9 于 2026-12-09 成为默认版本，提示词上限 4096 字符，约为 V8.2 的四倍。能写长不等于该写长，越靠后的词越不管用。

## 本 skill 用的参数

描述写在前，参数放最后，参数之间一个空格，末尾不加标点。

| 参数 | 用法 |
|---|---|
| `--ar 16:9` / `--ar 21:9` | 由用户选 |
| `--v 9` | 固定写上，避免账号默认版本变化后结果对不上 |
| `--stylize` | 0–1000，默认 100。场景 200、分镜 150 起步；要更像提示词就降，要更有味道就升，每次动 50 |
| `--thinking` | 位置关系多时加。更听话，但画面会更直白，也更慢 |
| `--no` | 排除少量单个词。词组会被拆开理解，`white background` 会伤到白衣服 |
| `--seed` | 做对比时固定，其他时候不写。锁不住角色，也锁不住场景 |
| `--p` | 只用用户给的真实代码 |
| `--raw` | 不写。官方说它会关掉自动美化；用户在场景图上对比过，没有明显区别 |
| `--hd` | 用户要高分辨率时写。一般先用默认分辨率挑构图，选中的再放大 |
| `--chaos` | 0–100。想看不同构图时用 10–20，定稿不写 |

每次出图大约用的 GPU 时间：V9 标准 1 分钟、HD 2 分钟；开 thinking 为 2.5 和 3.5 分钟；4K 放大 2.5 分钟（第三方整理的官方数据）。

**V9 不支持，不要写**：`--oref`、`--ow`、`--cref`、`--cw`、`--q`、`--turbo`、`::` 权重。用户贴来的旧提示词里有，就删掉并说明。

## P 码和情绪板

- `--p` 调用用户的个性化或情绪板。代码原样保留，不编造，也不当成强度数字。用户说“P 调到 500”时，先问是代码还是想加强风格。
- 用户在网页上已经选好时，正文不写 `--p`，提醒保持开启。
- 风格太强或太弱，调 `--stylize`，不换代码。
- 情绪板不能和 `--sw`、`--sv` 一起用。
- `--sref` 是另一种功能（风格参考），不和 `--p` 混为一谈。用户给了 sref 码就原样写，`--sw` 默认 100。
- 纯文字方式时，如果用户账号还开着个性化或情绪板，提醒先关掉，不然风格会混进来。

## Edit Model

在选定的图上改，用来换角度、换光线、把人放进场景。官方说它比以前更能保持人脸和角色在不同场景里一致。

- 最多 4 张参考图。写指令时按 `image 1`、`image 2` 指代，并说明各自是什么。官方文档没查到这种叫法，待验证；认错图时改用内容指代，例如 `the woman in the white robe`。
- 附件菜单默认是“按提示词编辑”；只想借感觉时，改选“用作灵感”。
- 一般沿用第 1 张图的画幅，所以场景图放第 1 张。
- 指令只写要改什么、要保留什么，一次一件事。可以用选区只改局部。
- 不听指令时可以试 `--raw`，官方说能控制得更准。这里还没试过。
- V9 图的编辑目前由 V8.2 编辑模型完成，出来的是 V8.2 的图，质感可能有差别。所以主图先在 V9 里挑到满意，再编辑。
- 改歪了退回选定的那张重改，不在改歪的图上接着改。

## 来源

官方：[版本](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)、[参数表](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List)、[Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model)、[GPU 用量](https://docs.midjourney.com/hc/en-us/articles/32016412137741-GPU-Speed-Fast-Relax-Turbo)、[情绪板](https://docs.midjourney.com/hc/en-us/articles/39193335040013-Moodboards)、[个性化](https://docs.midjourney.com/hc/en-us/articles/32433330574221-Personalization)、[风格参考](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference)、[提示词基础](https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics)、[Raw](https://docs.midjourney.com/hc/en-us/articles/32634113811853-Raw)、[No](https://docs.midjourney.com/hc/en-us/articles/32173351982093-No)

第三方整理：[V9-FACTS](https://github.com/freebeatfit/awesome-midjourney-v9-prompts/blob/main/V9-FACTS.md)、[midjourney-realism](https://github.com/jessemetcalfe/midjourney-realism)
