# 微信公众号医学文献写作助手

`wechat-paper-writer` 是一个 Codex 技能。给它一篇医学或科研论文，可一键整理原文与图表、生成三份 Word、撰写公众号双版 Markdown，并按原文核查定稿。

## 安装

从 GitHub 下载主分支，获取最新工作流。把包含 `SKILL.md` 的整个目录命名为 `wechat-paper-writer`，再放到以下任一位置。

| 使用范围 | 安装位置 |
| --- | --- |
| 当前用户的所有项目 | `$HOME/.agents/skills/wechat-paper-writer/` |
| 仅当前项目 | `<项目目录>/.agents/skills/wechat-paper-writer/` |

在 Codex 打开一个有权访问输入与工作目录的项目，在提示中用 `$wechat-paper-writer` 调用。若技能未出现在选择器中，重新打开会话。参见 [Codex 技能安装与发现](https://developers.openai.com/codex/skills)。

## 一键使用

在 Codex 附上论文 PDF 或提供可访问的本地路径。把下面的示例目录替换成自己的实际路径即可。

```text
$wechat-paper-writer 对附件论文执行公众号全流程。
工作目录："/path/to/my-wechat-work"
期号：018
```

也可以用 DOI 启动。全文读取与提图以可访问的原文 PDF 为准。

### 自定义路径

| 参数 | 用途 |
| --- | --- |
| `PDF 路径` | 可选。用于读取未随消息附上的本地原文。 |
| `工作目录` | 期次查找、DOI 去重和默认交付位置。可使用绝对路径，也可用相对于当前项目目录的路径。省略时用 `private/paths.md` 中指定的本机默认路径。未配置时用当前项目的 `output/`。 |
| `交付目录` | 可选。指定后将本期定稿及附件另存到该目录下的同名期目录。 |
| `期目录` | 可选。直接指定一个已建档的期次。工作目录内也可按期号查找。 |
| `JCR 数据路径` | 可选。可指向自己的 XLSX 文件、Markdown 索引文件或索引目录。 |

路径含空格时加引号即可。期号可省略，由工作目录内现有期次确定；空目录从 `001` 开始。技能模板始终以 `SKILL.md` 的位置为基准加载。

## 工作流与交付

1. **原文入库。** 核对 DOI、在线发表日期、期刊和原题，按 `YYYYMMDD_期刊名_文章原标题.pdf` 存入 `<期名>/`。首页截图、正文主图和主表保存到 `<期名>_附件/`。
2. **生成三份 Word。** 交付 `<期名>_Codex提示词.docx`、`<期名>_绘图提示词.docx` 和 `<期名>_贴图小红书文本.docx`。绘图提示词和贴图小红书文稿先起稿再复核。绘图环节提供 `image2.6` 与 Nano Banana 3 共用提示词，需自行生成的图片可以留空。
3. **写稿与校对。** 用原文 PDF 和 Codex Word，按 003 写成机制深读版与临床转化版，再按 004 分别核查，交付 `<期名>_01.md` 和 `<期名>_02.md`。需要打包三份 Word 时，在请求里明确指定 ZIP。

也可只调用一个步骤，例如「只生成绘图提示词」「按 004 校对这两份 Markdown」或「只重截论文首页」。

## 期刊指标

默认查 [JCR 2025 Markdown 索引](references/jcr-2025/README.md)。索引包含常用指标字段，可以按刊名或 ISSN 查询。需要其他工作簿字段，或者使用不同年份的资料时，传入自己的 `JCR 数据路径`。指标无法核实时省略。数据来源为 Clarivate 的 [Journal Citation Reports](https://journalcitationreports.zendesk.com/hc/en-gb/articles/28351332957201-Citing-the-Journal-Citation-Reports)。

## 发布目录

- [SKILL.md](SKILL.md) 是技能入口，`agents/` 保存界面设置，`references/` 保存工作流和模板。
- 发布包包含 JCR Markdown 索引。论文 PDF、二维码、原始 JCR 工作簿和各期交付都使用本地文件。公众号发布稿默认省去二维码。需要带码时，提供本地素材路径。
- 路径可自定义。将正式稿件保存在 GitHub 仓库之外，或使用仓库中已忽略的 `output/`。
