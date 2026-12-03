# 视频生成技能库

Seedance 视频提示词、导演分镜与生成工作流的分类备份。

- **统一入口**：[video-generation/SKILL.md](video-generation/SKILL.md)
- **完整分类**：[技能索引](video-generation/references/skill-catalog.md)
- **备份核对**：[文件清单与 SHA-256](backup-manifest.json)

## 分类

| 目录 | 内容 |
|---|---|
| `video-generation/seedance-2.0/seedance-20/` | 2.0 主技能、全部专项子技能、参考资料、脚本、测试、图片、字体和许可证 |
| `video-generation/seedance-2.5/sd25-pe/` | 2.5 提示词优化器 |
| `video-generation/directing/` | 分镜、通用导演、写实微表情、动作与连续性四套规范 |
| `video-generation/snapshots/` | 安装版分镜与工作区独立文件原始副本 |

2.0 专项按创意与提示词、摄影表演美术、声音、连续片段、质量与问题排查、平台流程、多语言示例及词汇分类。分类通过索引完成，保留原文件布局，避免破坏模块内部引用。

## 安装与调用

将整个 `video-generation` 文件夹复制到个人技能目录（通常为 `~/.codex/skills/`），不要只复制入口文件。重新加载技能后，可用 `$video-generation` 调用，或用中文提出 Seedance 视频提示词需求。也可以直接读取仓库中的入口文件。

例如：`使用 $video-generation，把下面的剧本整理为 Seedance 2.5 分镜和完整提示词。`

本集合主要组织提示词与制作方案。实际视频生成需要另外可用的生成服务；上传备份不代表已调用视频模型。

## 来源与完整性

备份日期：2026-12-03（Asia/Shanghai）。原技能及其配套资源按字节保留，文件哈希见清单；新增统一入口、分类索引与界面元数据。连续性导演原文件 `11.7SKILL.md` 另复制为标准入口 `SKILL.md`。

工作区与安装版分镜内容不同，分别保存。独立旧稿仅供恢复，不叠加到当前工作流。

Seedance 2.0 保留原作者信息及 [MIT 许可证](video-generation/seedance-2.0/seedance-20/LICENSE)，字体保留 [OFL 许可证](video-generation/seedance-2.0/seedance-20/assets/fonts/OFL.txt)。其他来源文件不因本次整理统一变更授权。原技能中的版本、API 和平台限制是备份快照，实际调用时应核对当前官方信息。
