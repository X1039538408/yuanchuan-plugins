# 模块索引

必读项提供每轮基本流程；条件项按需读取，不整库加载。

| ID | 类型 | 文件 | 加载条件 |
| --- | --- | --- | --- |
| dialogue | 共创 | [dialogue.md](dialogue.md) | 澄清关键缺口，继承已确认决定 |
| preferences | 配置 | [preferences.md](preferences.md) | 默认创意、声音和交付偏好 |
| observation | 输入 | [observation.md](observation.md) | 有图片或其他参考素材 |
| intent | 约束 | [intent.md](constraints/intent.md) | 用户要求、冲突和局部修改 |
| reference | 约束 | [reference.md](constraints/reference.md) | 有图片、视频、音频或首尾帧 |
| state | 约束 | [state.md](constraints/state.md) | 接触、拿放、数量变化或连续多镜头 |
| camera-space | 约束 | [camera-space.md](constraints/camera-space.md) | 机位、镜头变化、视角或转场 |
| storyboard | 约束 | [storyboard.md](constraints/storyboard.md) | 用户确认宫格后的格间连续性、画幅和状态 |
| audio | 约束 | [audio.md](constraints/audio.md) | 台词、声音、音乐或明确静音 |
| action | 创意 | [action.md](creative/action.md) | 动作、情绪、表演需要展开 |
| camera | 创意 | [camera.md](creative/camera.md) | 需要选择镜头语言 |
| atmosphere | 创意 | [atmosphere.md](creative/atmosphere.md) | 光影、色彩、质感和环境表达 |
| rhythm | 创意 | [rhythm.md](creative/rhythm.md) | 多动作节奏、分镜、剪辑和停顿 |
| story | 创意 | [story.md](creative/story.md) | 扩写剧情、动机或因果衔接 |
| storyboard-grid | 创意 | [storyboard-grid.md](creative/storyboard-grid.md) | 用户确认后设计四宫格或九宫格分镜 |
| terminology | 知识 | [terminology.md](knowledge/terminology.md) | 术语理解或精确转译 |
| film-style | 知识 | [film-style.md](knowledge/film-style.md) | 用户提出影片、摄影风格或审美方向 |
| output | 交付 | [output.md](output.md) | 讨论与可复制提示词交付 |
| platforms | 格式 | [platforms.md](adapters/platforms.md) | 用户需要指定平台的素材引用格式 |
| image-generation | 适配 | [image-generation.md](adapters/image-generation.md) | 用户确认宫格且当前宿主提供生图工具 |
| quality | 检查 | [quality.md](quality.md) | 每次交付完整提示词前 |

各模块使用同一份当前任务信息：实际观察、用户目标、已确认决定、暂定补全、待决问题、动作与镜头安排。它们是内部工作信息，不要求用户填写表格，也不要求展示推理过程。冲突处理依据 [intent](constraints/intent.md)；平台素材格式仅在 [platforms](adapters/platforms.md) 维护。