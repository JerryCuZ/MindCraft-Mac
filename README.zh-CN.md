[English](README.md) · 简体中文

[![MindCraft · 换个 AI，不用从头讲起。把选好的聊天记录、文件和交接说明交给新 AI 或接手的人。](docs/cover-zh.png)](https://jerrycuz.github.io/MindCraft-Mac/zh.html)

**换个 AI，不用从头讲起。** 选整段已导入的聊天记录，或只选关键几句，记得带上后来改主意的那条。附上文件，写下下一步，MindCraft 就能在 Mac 上把它们打成一个 ZIP。

接手的人解压后，用浏览器打开 `READ_ME.html` 就能读。本机 AI 助手如果能使用 MindCraft，先验包，通过后再读 `FOR_AGENT/HANDOFF.md`。双方都能核对同一份原话和文件。

**[看实录 · Claude → Codex，44 秒](https://jerrycuz.github.io/MindCraft-Mac/zh.html#handoff)**　·　[读月报示例里的三条消息](https://jerrycuz.github.io/MindCraft-Mac/month-zh/READ_ME.html)　·　[带上自己的聊天记录](#带上自己的聊天记录)

**[免费下载 Mac 版](https://github.com/JerryCuZ/MindCraft-Mac/releases/download/v0.1-preview.2/MindCraft-macOS-arm64.zip)** · 仅限 Apple 芯片 · 0.1 预览版（253）· 15.4 MB · 无需登录

**首次打开可能被拦截。** 此预览版没有 Apple Developer ID 签名，未经 Apple 公证。测试机上的 Gatekeeper 默认拦截了这份下载。

换个场景试试。[看旅行演示，40 秒](https://jerrycuz.github.io/MindCraft-Mac/zh.html#watch) 或[打开旅行交接包](https://jerrycuz.github.io/MindCraft-Mac/trip-zh/READ_ME.html)。

想离线看看？[下载画廊和书签示例合集](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/MindCraft-examples.zip)，解压后打开 `START.html`。合集只供浏览，不用装 App。

**只想读别人发来的交接包？** 无需安装。确认来源可信后，完整解压，打开 `READ_ME.html`。

## 首次安装

已经装过 MindCraft？先保留原版。需要更新时，请先保存工作并退出旧版，切勿同时运行两份。新版本可能需要重新确认权限。

1. 点页首的「免费下载 Mac 版」，在「下载」中双击 `MindCraft-macOS-arm64.zip` 解压。绿色 **Code** 按钮下载的是仓库文件。
2. 把解压出来的 **MindCraft** 拖到「应用程序」，从那里双击打开。正常打开就可以试做第一份交接包了。

**如果只提示 Apple 无法验证 MindCraft 是否包含恶意软件**，请点「完成」。若提示应用已损坏、会损坏电脑或已检测到恶意软件，请停止。

确认下载来自 `JerryCuZ/MindCraft-Mac`、文件完整且你信任这个版本后，才考虑[为这个 App 添加例外](https://support.apple.com/zh-cn/102445)。打开 **系统设置 → 隐私与安全性 → 安全性**，点 MindCraft 旁的「仍要打开」。再次弹窗时，确认显示的仍是 MindCraft 再继续。Mac 可能要求你验证身份。

**找不到「仍要打开」？** [按钮通常只显示约一小时](https://support.apple.com/zh-cn/guide/mac-help/mh40617/mac)。如果隔了一段时间，可再双击同一份 App，然后回到设置。仍没有按钮或拿不准时，请停在这里，改看免安装示例。

<details>
<summary>核对下载文件和系统版本</summary>

[下载校验值](https://github.com/JerryCuZ/MindCraft-Mac/releases/download/v0.1-preview.2/SHA256SUMS.txt) · `MindCraft-macOS-arm64.zip`

SHA-256 `080eae02629113c628f156d2b404f724a80ace2be4067af46bb8a294095407ad`

想自行核对文件，可以在 Mac 的「终端」输入 `shasum -a 256`，加一个空格，把下载的原始 ZIP 拖进去，按回车。逐位比对结果和上面的 64 个字符。不一致就停止。校验值能核对文件，不能证明应用安全。

我们在一台装过 MindCraft 的 Apple 芯片 Mac（macOS 27.2.1）上实测了 253。单独允许这份下载后，成功保存了旅行交接包。退出再打开时没有再次被拦，能读回保存的 ZIP。尚未在全新环境、第二台 Mac 或标注的最低版本 macOS 11.3 上验证。

</details>

## 在 App 里试做第一份交接包

1. 在空白草稿选 **浏览交接示例 → 旅行规划**。已有草稿时从「帮助」进入。英文示例会在新窗口打开，不用导入私人文件或授权读取聊天。
2. 点 **下一步**。默认选中 6 个文件、7 条记录，`private` 文件夹没勾选。再点 **下一步**，读一下写好的交接说明。
3. 点 **生成交接包**，用 **预览交接包** 看看对方会收到什么。确认后点 **保存 ZIP**。文件保存在你的 Mac 上，由你决定发给谁。

想再看一遍？选 **打开材料 → 本机保存的交接包 → 查看交接包**，不用重新找文件。

[版本记录](https://github.com/JerryCuZ/MindCraft-Mac/releases) · [免费使用条款](LICENSE.zh-CN.md) · [第三方声明](THIRD_PARTY.md)

## 带上自己的聊天记录

Claude 对话的标题还是「月报导出支持 CSV 和 PDF」。真正决定下一步的，是聊到一半时这句话。

> 计划有变。财务得自己改数字，所以这次只做 CSV，PDF 先不做。把任务改成一句话。

1. **找到对话。** 在 Claude 桌面版打开目标对话。在 MindCraft 点 **添加对话 → Claude**。授权后，输入「月报导出」，按当前对话的标题查找。核对结果，点 **加入这场对话**。
2. **选好消息。** 勾选原始需求、Claude 的第一版答复和改需求的这句话。在交接说明里写下「接着做月报导出。请按最新决定写一条验收标准，并说明原因。」然后生成并保存 ZIP。
3. **交给 Codex。** 把 ZIP 放到本机 Codex 新会话能访问的位置，告诉它「先用 MindCraft 验包，再按包里的要求接着做」。演示里，Codex 写出了验收标准，也说清了为什么先不做 PDF。财务得自己改数字，所以这次只导出 CSV。

在 **添加对话** 里也可以选 Codex 或 DeepSeek。其他平台的片段可以用 **粘贴文本** 加入。需要的文件单独添加。

发送前，预览一下有没有缺失的消息或节选。只有选中的消息和文件会随说明一起发出。草稿留在自己的 Mac 上，平台账号之间不会自动同步聊天记录。

![同一份 ZIP 里有给人看的阅读页，也有给 AI 助手的交接说明。](brand/handoff.svg)

**新对话打不开 ZIP？** 在交接包预览里选「交给聊天 AI」，保存阅读版 TXT，上传到新对话。页面列出的其他文件按需另附。

## 收到交接包，怎么打开？

**用浏览器**　确认来源可信后，完整解压 ZIP，双击 `READ_ME.html`。点文件名就能看原件。把解压出来的文件放在一起，链接才能正常打开。

**用 MindCraft**　点 **打开材料 → 选择收到的材料**，选原始 ZIP，再点 **阅读、回复或解压**。只想阅读时，无需建立工作文件夹。

**交回成果时**，附上改好的文件，先说结果，再写清哪些限制还有效、什么事还等人拍板。如果写了中英文两版，分开读一遍。只看其中一版，下一班同事知道该怎么做吗？

<details>
<summary>看个例子，周五画廊要审几块展板？</summary>

原本有七块展板可以审。后来接班的同事发来一条消息。

> 这次可以审六块，比原来少一块。A-2 多留了一块做样品。周五 09:40 在 S 室，只限当班同事内部审阅，不能发布或安装。周一暂存 P 室的申请没通过，不用另找地方。

这是改过的表。

| 展板编号 | 总数 | 已留样 | 可以审阅 |
| --- | ---: | ---: | ---: |
| A-02 | 7 | 2 | 5 |
| A-2 | 3 | 2 | 1 |
| A-08 | 2 | 0 | 不参加 |

**六块是怎么算的？** A-02 有五块，A-2 有一块。多留的那块已经算进表里了。

</details>

## 用一份交接包试试本机 AI 助手

- [画廊回件](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/Gallery-return.zip)　试下面的问题，只需这份 ZIP。
- [上一班的原包](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/Gallery.zip)　和回件对照，找出哪一行改了。
- [书签清点](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/%E4%B9%A6%E7%AD%BE.zip)　换个中文例子，试算可用数量。

如果 Mac 上装了 MindCraft，AI 助手也能在本机运行命令，可以把交接包交给它，试着这样问。

> 先用 MindCraft 验包，通过后再读。请用几句话告诉周五当班的同事，能审几块展板、怎么算的，还有哪些事不能做。

验包后，助手可以从 `FOR_AGENT/HANDOFF.md` 开始读。这个任务不用装插件，也不用授权控制屏幕。验包能核对文件是否完整，发件人身份还得自己确认。

## 遇到问题？

**安全或隐私问题请[私下报告](https://github.com/JerryCuZ/MindCraft-Mac/security/advisories/new)。** 如果没勾选的内容出现在包里，先停止分享。[查看报告说明](SECURITY.md)

一般使用问题可以[公开提问](https://github.com/JerryCuZ/MindCraft-Mac/issues/new/choose)。举个虚构的例子就好，请别贴真实文件、聊天记录或日志。

<details>
<summary>核对示例合集的大小和 SHA-256</summary>

`MindCraft-examples.zip` · 64,047 bytes

SHA-256 `427bb792b131b4a6ad13be99a7e4a18369caeea4173e82c23559a11a906e8d8c`

</details>
