# 说人话 · shuorenhua

一个帮 Codex 把中文写清楚的 Skill。它根据读者和任务调整用词、语气和信息顺序，让日常回答好懂、技术说明准确、长文容易跟着读。

## 安装

将仓库克隆到 Codex 的个人 Skill 目录。

```bash
git clone https://github.com/codeManZuo/shuorenhua.git ~/.codex/skills/shuorenhua
```

如果该目录已有安装，可将本仓库中的 `SKILL.md`、`agents/` 和 `references/` 同步到现有目录。打开新的 Codex 对话后，输入 `$shuorenhua` 即可指定使用。

## 使用

```text
$shuorenhua 用一个具体例子解释接口幂等，我刚接触后端开发。
$shuorenhua 把这段故障说明改得好读一些，保留时间、影响范围和验证结果。
$shuorenhua 把下面的开发进度整理成两句话，发给项目负责人。
```

简单问题直接回答。讲技术时保留必要的术语和条件，遇到读者不熟悉的概念就顺手解释。润色已有内容时，保留原文中的事实、判断力度和作者语气。

## 示例

已知支付回调的重复写入问题已经修复，8 个相关测试全部通过，修复尚未部署。

| 改写前 | 改写后 |
| --- | --- |
| 回调链路幂等防护能力已收口，相关验证已绿，稳定性得到保障。 | 已修复支付回调重复写入的问题，8 个相关测试全部通过。修复目前尚未部署。 |

## 文件

- [SKILL.md](SKILL.md) 包含通用规则和不同任务的写作方法。
- [表达问题目录](references/language-patterns.md) 说明如何识别和修改怪词、翻译腔及生硬句式。
- [场景与改写示例](references/examples.md) 给出日常问答、研发沟通和文本润色的示例。
