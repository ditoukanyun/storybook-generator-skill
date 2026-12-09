# handraw-style 绘本画风

画风目录来自 [yang0 的 handraw-style](https://github.com/yang0/handraw-style)。以下名称和特征针对绘本做了调整。用户只说「用 handraw-style」时，按故事氛围、读者年龄和人物动作选一款，说明选择理由。用户指定编号或名称时，使用对应的画风。

| 画风编号 | 旧编号 | 绘本预设 | 用于出图的视觉特征 |
| --- | --- | --- | --- |
| `FB-026` | `233` | 温暖水粉彩铅 | 柔和水粉色面，细彩铅颗粒与排线，轮廓圆润。适合需要看清表情的生活场景。 |
| `FB-029` | `251` | 儿童蜡笔绘本 | 粗蜡笔涂痕，简化造型，轻柔明亮的色彩。适合低龄动作页。 |
| `FB-033` | `266` | 森系儿童插画 | 柔和绿与大地色，圆润的平面色块，柔光和简洁空间。适合自然探索和动物故事。 |
| `FF-016` | `273` | 手撕纸拼贴 | 撕纸边缘，简单的纸块叠层，略夸张的轮廓和留白。适合突出动作和物件。 |
| `FH-028` | `182` | 透明水彩淡彩 | 浅色水彩薄涂，湿润晕边，大面积纸白。适合安静的场景和轻柔的情绪。 |

## 查找其他画风

1. 先看上表。其他画风从已安装的 `handdraw-style-prompter` 的 `references/styles.json` 查询。没有本地目录或本地没有对应条目时，查[上游画风目录](https://github.com/yang0/handraw-style/blob/master/skills/handdraw-style-prompter/references/styles.json)。
2. 分类编号匹配 `number`。旧数字编号可带 `#`，用同一版本的 [style_alias_map.json](https://github.com/yang0/handraw-style/blob/master/skills/handdraw-style-prompter/references/style_alias_map.json) 中的 `legacy_to_new` 转为分类编号。
3. 按名称查找时，优先匹配预设名称、`generation_name` 或 `reference`。简称只在唯一匹配时采用。有多个匹配时列出候选。只读取相关条目。目录不可读或找不到编号时说明原因，提供上表中的近似选项。

## 写入绘本提示词

1. 从选中条目的 `traits` 提炼笔触、材质、色彩和造型，写入 `01-character-style-bible.md`。同时记录上游画风编号和名称，便于下一次继续出图。
2. 将视觉特征写入每页提示词的主风格字段。画风编号、作者或作品名称留在项目记录里。角色相貌、服装、道具和故事场景沿用本书设定。用本书分镜确定画幅和留白，用后期排版处理正文。
3. 先在试出图页检查所选笔触、材质和角色是否稳定。双版把同一段画风描述用于横竖两版，再按各自画幅安排景别和文字区。
