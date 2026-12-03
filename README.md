<div align="center">

# Social Cover Skill

为已有视频、照片或脚本设计封面，让画面和短标题在信息流里也能看清。

小红书 · 抖音 · 快手 · 视频号 · B站 · YouTube

[安装使用](#安装) · [封面示例](#用法) · [六种布局](#设计流程) · [Skill 指南](SKILL.md)

</div>

这是一个纯指令型 Agent Skill，入口是 [`SKILL.md`](SKILL.md)。有合适的图片编辑工具时，Agent 可按流程制作封面；没有出图工具时，交付文案和排版说明。本仓库不包含渲染器、抽帧脚本或字体。

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 安装，按提示选择 Agent 宿主和安装范围（需要 Node.js 与 npm）：

```sh
npx skills add https://github.com/yuzhang-zhong/social-cover --skill social-cover
```

也可以用 Git 手动安装。GitHub Copilot 项目级示例，在目标项目根目录执行：

```powershell
git clone https://github.com/yuzhang-zhong/social-cover.git .github\skills\social-cover
```

Claude Code 个人级示例（PowerShell）：

```powershell
git clone https://github.com/yuzhang-zhong/social-cover.git "$HOME\.claude\skills\social-cover"
```

其他支持 Agent Skills 的宿主，将本仓库放入其技能目录，保持 `social-cover/SKILL.md` 层级即可。技能发现与加载方式以宿主文档为准；未逐一验证所有客户端。

## 用法

### 从已有素材做封面

上传视频或照片后，在 Agent 对话中描述平台和素材事实：

```text
使用 social-cover，给这条猫爬架视频做小红书和抖音封面。
素材里有成品画面，总费用 950 元，全程没有在墙上打孔。
先给一个推荐方向，标题不要堆字。
```

基于上述示例事实，一种文案方向是：

| 项目 | 示例方案 |
| --- | --- |
| 封面主标题 | 950元<br>不打孔猫爬架 |
| 小红书配套标题 | 租房养猫：950元免打孔猫爬架 |
| 抖音配套标题 | 租房不打孔，950元怎么做猫爬架 |
| 布局方向 | `number` 数字主导，以成品画面衬托费用 |

这是一份文字方案示例，没有附带已渲染图片。实际制作时，需要先看素材，再确定选帧、裁切和文字位置。

### 没有图片，先做纯文字方案

```text
使用 social-cover，做一张小红书封面，主题是“租房养猫怎么安排活动空间”。
没有照片，先给纯文字排版方案，不要编造费用和改造效果。
```

也可以上传旧封面要求精简，或附上往期封面，让新一期沿用系列的配色、标签和布局。

## 设计流程

先确认封面给谁看、内容能带来什么、素材里有什么证据，再选画面与文案。主标题尽量控制在约 12 个视觉字符单位以内，最多两行；辅助文字只放必要的证据或条件。字数是排版建议，不是平台限制。

按素材选择布局：

| 布局 | 适合的素材 | 排版重点 |
| --- | --- | --- |
| `split` 前后对比 | 同视角、变化明显的真实前后画面 | 两侧比例一致，清楚标记前后 |
| `grid` 多图比较 | 两到四个可比较的版本 | 统一裁切与间距 |
| `number` 数字主导 | 价格、面积或数量就是看点 | 突出一个有依据的数字 |
| `hero` 主视觉 | 主体突出，画面有留白 | 文字避开主体 |
| `band` 文字色带 | 画面有用，但背景较杂 | 用色块承载文字 |
| `type` 纯文字 | 只有主题，没有可用图片 | 靠字号与留白建立层次 |

每个平台分别调整裁切。具备出图和看图工具时，还会检查缩略图里的文字是否可读、主体是否清楚，以及界面遮挡和内容真实性。无法执行的检查会注明，不会写成已通过。

## 平台适配与交付

每次默认推荐一个方向，交付封面文字、各平台配套标题、排版说明和实际完成的检查。只有工具确实导出图片后，才会提供图片文件及使用位置。

| 发布场景 | 建议起始画布 | 比例 |
| --- | --- | --- |
| 小红书竖版封面 | 1080 × 1440 | 3:4 |
| 抖音竖版封面 | 1080 × 1920 | 9:16 |
| 快手 / 视频号竖版封面 | 1080 × 1920 | 9:16 |
| B站封面备选 | 1440 × 1080 | 4:3 |
| YouTube 常规视频缩略图 | 1280 × 720 | 16:9 |

这些是设计起点，不是官方上传规格。B站按发布入口另考虑 16:9 版本；YouTube Shorts 不能直接套用常规视频缩略图规则。平台裁切和界面遮挡可能变化，发布前需检查应用内预览。

## 使用边界

默认使用已有素材，不编造价格、数据或前后对比，不承诺点击率，也不自动发布到社交账号。不会未经授权把素材交给外部服务，或默认调用图片生成服务。

看图、抽帧、导出文件取决于宿主工具。字体和素材需要具备相应用途的授权；本 Skill 不提供授权素材库。

## 相关项目

- [roblox-style-video](https://github.com/yuzhang-zhong/roblox-style-video)：Roblox 方块人短视频 Skill，包含角色比例约束、分镜和本地 3D 预演。
- [minecraft-style-video](https://github.com/yuzhang-zhong/minecraft-style-video)：Minecraft 体素短视频 Skill，包含像素比例约束、分镜和本地动画预览。
- [livestream-style-video](https://github.com/yuzhang-zhong/livestream-style-video)：直播视角短视频 Skill，包含机位设计、纯净底片提示词和直播界面叠加。
