# qu-ai-wei · Muse 头条适配版

简体中文去 AI 味改写技能：保留事实、判断强度、限定词与作者声口，把 AI 腔改回人话。

本仓库基于 [LifelongLazyLearner/qu-ai-wei](https://github.com/LifelongLazyLearner/qu-ai-wei) v0.12.0（提交 7489e16999fbfd71cf135af2e89c0f4a2930e618）修改，适配 Muse 自定义技能格式与今日头条内容工作流（前沿 AI 信息二创、小说推荐稿）。

## 与上游的差异

- 上游规则原文（`SKILL.md`、`references/`）**未改动**，逐字保留。
- 新增 `skill.yaml`：Muse 技能元数据（来源、许可证、安装日期）。
- 新增 `MUSE-ADAPTATION.md`：头条场景适配层——触发场景、与七维度合规审稿的衔接、限定词与事实守恒对账、改完直接交付不设等回复关卡、自动发布为条件授权。
- 排除上游 `tests/` 与 `.github/workflows/` 等开发文件；本仓库无任何可执行脚本。

## 安装

把本目录复制到 Muse 的自定义技能目录：

```text
~/workspace/custom-skills/qu-ai-wei/
```

目录内应包含 `SKILL.md`、`skill.yaml`、`MUSE-ADAPTATION.md`、`references/`、`LICENSE`、`VERSION`。无依赖、无需运行任何脚本。删除该目录即完全卸载。

## 使用

对成稿说「去 AI 味」「改得说人话」「太生硬了」即可触发。改写保留事实、数字、限定词（部分/最高/预计/可能）与来源归属，交付终稿并附打磨报告与守恒核对。去 AI 味只改表达质量，不伪装未使用 AI，不协助规避平台政策；AI 生成标注按平台现行规则处理。

## 许可证

MIT。Copyright (c) 2026 @LifelongLazyLearner，完整声明见 [LICENSE](LICENSE)。本仓库的适配文件（`skill.yaml`、`MUSE-ADAPTATION.md`、本 README）同样以 MIT 发布。
