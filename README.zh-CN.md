<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/wordmark-light.svg">
    <img src="brand/wordmark.svg" width="275" alt="MindCraft">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; 简体中文</p>

**换个 AI，不用从头讲起。**

MindCraft 把你选的对话原文和相关文件一起打成一个 ZIP。换到另一个 AI 平台，之前你问了什么、AI 怎么回答、后来为什么改了主意，都能按顺序回看。

**[免费下载 Mac 版](https://github.com/JerryCuZ/MindCraft-Mac/releases/download/v0.1-preview.1/MindCraft-macOS-arm64.zip)** · 仅限 Apple 芯片 · 0.1 预览版（249）· 15.4 MB

**首次打开可能被拦截。** 这个预览版没有 Apple Developer ID 签名，也未经过 Apple 公证。从 GitHub 下载的这份 App 没有通过测试机的 Gatekeeper 默认检查。

想先看看对方会收到什么？[下载示例合集](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/MindCraft-examples.zip)，解压后打开 `START.html`。合集只供浏览，不用装 App。

1. 解压 `MindCraft-macOS-arm64.zip`。如果已有同名应用，请保留原版，别覆盖。首次安装时，把 **MindCraft** 拖进「应用程序」，从那里打开。
2. 选一份可以分享的文件，写一句接下来要做什么。预览后保存 ZIP。无需注册，也不用授权读取对话。

<details>
<summary>Mac 提示无法验证开发者？</summary>

先确认你从本页下载了 `MindCraft-macOS-arm64.zip`。只在信任来源、核对过下载，且系统仅提示无法验证开发者时，才考虑按 [Apple 的说明](https://support.apple.com/zh-cn/102445)，在「系统设置 → 隐私与安全性」里为 MindCraft 选择「仍要打开」。如果没有该选项，或者系统提示应用已损坏或会危害电脑，请停止。无需关闭系统保护。

应用声明的最低版本是 macOS 11.3。下载和系统检查在一台运行 macOS 27.2.1 的 Apple 芯片 Mac 上完成，尚未在最低版本或第二台 Mac 上验证首次启动。

SHA-256 `88134e07a769520e110aa302ce0ea75cdafcbe2983f9800e6bcf49b6d500c37a`

</details>

[版本记录](https://github.com/JerryCuZ/MindCraft-Mac/releases) · [免费使用条款](LICENSE.zh-CN.md) · [第三方声明](THIRD_PARTY.md)

## 在一个 AI 里讨论，换另一个接着做

比如，你在 Claude 里讨论报表怎么导出，准备换到 Codex 写代码。中间有这么一段对话。

> **你**　报表能不能导出 CSV 和 PDF 两种格式？
>
> **Claude**　PDF 里要带上图表吗？
>
> **你**　PDF 先不做了。财务还得改数字，给他们 CSV 就行。

在 MindCraft 里，你可以选中整段已导入的对话，也可以只选这三句。带上最新的代码，保存 ZIP，交给 Codex 时说一句「先用 MindCraft 验包，再按我们商量好的方案做导出」。它能看到最初的想法，也能看到后来为什么只要 CSV。

发送前，在预览里留意有没有缺失的消息或节选。只有勾选的消息和文件会随说明一起发出，草稿留在自己的 Mac 上。

![同一份 ZIP 里有给人看的阅读页，也有给 AI 助手的交接说明。](brand/handoff.svg)

**新对话打不开 ZIP？** 在交接包预览里选「交给聊天 AI」，保存阅读版 TXT，上传到新对话。页面列出的其他文件按需另附。

## 收到交接包，怎么打开？

确认来源可信后，完整解压 ZIP，双击 `READ_ME.html`，用浏览器就能离线阅读。想看原件，点文件名就行。把解压出来的文件放在一起，页面上的链接才能正常打开。

如果改了文件，把改好的那份发回去，再说说还有什么没定下来就好。读和回都不需要安装 MindCraft。

<details>
<summary>看个例子，周五画廊要审几块展板？</summary>

原本有七块展板可以审。后来接班的同事发来一条消息。

> A-2 又多留了一块做样品。周五还是 09:40 在 S 室审。周一把展板暂放在 P 室的申请没通过。

这是改过的表。

| 展板编号 | 总数 | 已留样 | 可以审阅 |
| --- | ---: | ---: | ---: |
| A-02 | 7 | 2 | 5 |
| A-2 | 3 | 2 | 1 |
| A-08 | 2 | 0 | 不参加 |

**周五审六块。** 多留的那块已经算进表里了。只有当班同事可以做内部审阅，还不能发布或安装。周一寄存的事到此为止，不用另找地方。

</details>

## 用一份交接包试试本机 AI 助手

- [画廊回件](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/Gallery-return.zip)　试下面的问题，只需这份 ZIP。
- [上一班的原包](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/Gallery.zip)　和回件对照，找出哪一行改了。
- [书签清点](https://github.com/JerryCuZ/MindCraft-Mac/raw/refs/heads/main/examples/%E4%B9%A6%E7%AD%BE.zip)　换个中文例子，试算可用数量。

如果 Mac 上装了 MindCraft，AI 助手也能在本机运行命令，可以把交接包交给它，试着这样问。

> 先用 MindCraft 验包，通过后再读。周五能审几块展板？帮我按表算一下。

验包后，助手可以从 `FOR_AGENT/HANDOFF.md` 开始读。这个任务不用装插件，也不用授权控制屏幕。验包能核对文件是否完整，发件人身份还得自己确认。

哪里用起来不顺手？欢迎在 Issues 里用中文或英文告诉我。举个虚构的例子就好，请别贴真实对话、文件、密钥、路径或日志。

<details>
<summary>核对示例合集的大小和 SHA-256</summary>

`MindCraft-examples.zip` · 64,047 bytes

SHA-256 `427bb792b131b4a6ad13be99a7e4a18369caeea4173e82c23559a11a906e8d8c`

</details>
