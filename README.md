# TROU

TROU 是一个独立的中文 AI Skill。它通过最少必要问答识别当前任务，区分事实、判断与假设，再调用自身框架交付商业判断、内容方案或完整口播文案。

TROU 不依赖其他商业与内容 Skill。

## 安装

支持 Skills CLI 的 Agent：

```bash
npx -y skills add Trnb331/trou-skill -g --all
```

也可以把 `skills/trou/` 整个目录复制到 Agent 的 Skills 目录，例如：

- Codex：`~/.codex/skills/trou/`
- 通用 Agents：`~/.agents/skills/trou/`

安装后使用：

```text
$trou 诊断这个任务，并直接完成最终成品。
```

自问自答测试：

```text
$trou 你现在是一名塔罗牌教学博主。请自问自答完成诊断，再调用 TROU 自身框架写一篇 60 秒口播稿。所有账号数据都作为实验假设。
```

## 主要能力

- 根据上下文选择一个当前最值得处理的任务
- 通过最少必要问答补齐关键约束
- 独立完成商业诊断、内容诊断与目标澄清
- 生成完整短视频口播稿
- 运行自问自答实验，并明确标记虚拟假设
- 不编造用户经历、数据、案例或验证结果

## 来源与许可

本项目是 [dontbesilent2025/dbskill](https://github.com/dontbesilent2025/dbskill) 的非官方衍生作品，参考上游版本 `2.18.15`、提交 `8282f010964601070334dd7350973386abff6d2b`。

TROU 学习并改编了上游“读取上下文、一次只推进一个结点、根据结果重新导航”的设计，并进行了以下修改：

- 改为独立内部工作流，不依赖上游或其他 Skill 才能运行
- 增加自问自答实验
- 增加诊断后直接生成完整成品
- 增加独立口播诊断与生成框架

项目依据 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 发布。使用时必须保留署名；未经许可不得用于商业用途。本项目不代表原作者认可或背书。
