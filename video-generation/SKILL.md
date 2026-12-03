---
name: video-generation
description: 将想法、剧本、分镜与参考素材整理为 Seedance 视频生成方案和可提交提示词；按 2.0、2.5 及导演专项路由，支持连续片段、声音和成片问题修正。用户要求视频提示词、分镜优化或 Seedance 工作流时使用。
---

# 视频生成 · Seedance 技能集合

本技能是本地技能集合的统一入口。先确定用户要交付提示词、分镜、工作流还是实际视频，按需读取下列模块；不要一次载入全部文件。

## 选择版本与交付

- 用户指定 Seedance 2.0：读取 [2.0 主技能](seedance-2.0/seedance-20/SKILL.md)，再按专项加载子技能。
- 用户指定 Seedance 2.5：读取 [2.5 优化器](seedance-2.5/sd25-pe/SKILL.md)。剧本或分镜需完整导演化处理时，先读取 [分镜导演](directing/storyboard-director-sd25/SKILL.md)，再由优化器完成编译。
- 用户没有指定版本：可先完成与版本无关的导演处理；只有版本会影响结果时才询问。不要把 2.0 的时长、素材上限、接口或语法当作 2.5 的事实。
- 用户明确选择某套导演规范时，采用该规范；不要将多个模块的默认摄影机、输出格式和自检报告要求全部叠加。
- 用户要求生成实际视频时，先产出适用提示词，再使用环境中真实可用且已获授权的生成工具。没有生成工具时交付提示词和必要提交设置，明确尚未生成视频。

## 导演专项

| 需求 | 读取 |
|---|---|
| 剧本转分镜、固定中文完整交付 | [storyboard-director-sd25](directing/storyboard-director-sd25/SKILL.md) |
| 文戏、动作戏、多人物、通用纯提示词 | [universal-seedance-director](directing/universal-seedance-director/SKILL.md) |
| 写实表演、微表情、台词、三阶段自检 | [cinematic-director-realism](directing/cinematic-director-realism/SKILL.md) |
| 站位、遮挡、道具运动、跨镜连续性、成片定向修正 | [cinematic-continuity-director](directing/cinematic-continuity-director/SKILL.md) |

完整分类和 2.0 专项入口见 [技能索引](references/skill-catalog.md)。

## 本集合的路径规则

- 此文件中相对路径均以本文件所在目录为基准；进入模块后，普通相对链接以该模块文件所在目录为基准。
- 2.0 模块中的 `[skill:名称]` 对应 `seedance-2.0/seedance-20/skills/名称/SKILL.md`；`[ref:名称]` 对应 `seedance-2.0/seedance-20/references/名称.md`。别名或文件名不一致时读取该包的注册表或搜索实际文件，不编造路径。
- 分镜导演依赖的 `sd25-pe` 使用本集合的 `seedance-2.5/sd25-pe/SKILL.md`，即使没有另外安装该技能也可读取。原模块保留的自动更新规则属于该模块的运行行为；整理、备份或阅读清单本身不触发视频提示词工作流。
- `snapshots/` 仅用于恢复历史或对比分歧，默认不参与生成。工作区分镜版作为主入口，原安装版单独保存。

## 共同交付检查

保留用户的角色、台词、参考编号、因果和结局。区分可观察的素材事实与推测。长故事按事件和状态交接拆分，承接人物、道具和空间状态。平台参数与创作正文按所选模块要求分开处理；价格、接口、模型编号与限制查询当前官方资料。提示词自检不等于成片验证，只有实际看过或听过的内容才能作为成片观察。
