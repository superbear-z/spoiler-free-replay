# spoiler-free-replay · 无剧透看球回放

A [Claude](https://claude.com) skill that finds the **full-match replay** of a
finished football game on Xiaohongshu (小红书 / RED) and plays it **fullscreen
from kickoff — without ever revealing the score**.

一个用于 Claude（Cowork / Claude Code）的技能（skill）。当你想补看某场已结束比赛的
回放、又不想被剧透时，它会替你把回放干净地放出来。

## 它做什么

- 确认比赛**已经结束**（过程中绝不告诉你比分）
- 在小红书找到**官方全场回放**（自动避开会直接露比分的「集锦」短视频）
- **全屏、从开场**开始播放
- 全程屏蔽比分、帖子标题、评论区里的剧透

核心原则只有一条：**用户绝对不能被剧透**——哪怕技能自己已经看到了结果，也绝口不提。

## 怎么用（触发示例）

装好后，在 Claude 里直接说，例如：

- 「帮我放 巴西 对 摩洛哥 那场的无剧透回放」
- 「找一下德国那场全场回放，我还不知道比分」
- 「在小红书上放 X 对 Y 那场比赛，注意别让我看到结果」

## 安装

**方式一（最简单）**：下载本仓库里的 `spoiler-free-replay.skill`，在 Claude 桌面应用
中导入（设置 → Capabilities 里可管理）。

**方式二（手动）**：把 `SKILL.md` 放进你的 skills 目录。

## 前提 / 依赖

- 需要 **Claude in Chrome** 浏览器扩展（技能靠它驱动浏览器）。
- 需要在该 Chrome 里**登录小红书网页版**。
- 目前针对小红书；其它平台思路相同（找全场回放 → 全屏从头放 → 屏蔽比分），
  但具体按钮位置需要现场适配。

## 工作原理（简述）

1. 用网页搜索只确认开球时间 / 对阵，判断比赛已踢完（忽略并且不复述任何比分）。
2. 在小红书搜「<队A> <队B> 全场回放」。
3. 点官方赛事卡片上的「查看回放」打开完整转播（而非集锦）。
4. 播放、调出控制条、点全屏，截图确认画面无比分后再交给用户。

详见 [`SKILL.md`](./SKILL.md)。

## License

[MIT](./LICENSE) © 2026 Boyao
