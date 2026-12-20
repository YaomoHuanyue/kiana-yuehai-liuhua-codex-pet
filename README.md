# 月海流华·琪亚娜 Codex 桌宠

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

《崩坏 3》琪亚娜“月海流华”主题的 Q 版 Codex 桌宠同人作品。

这是一个可直接安装的 Codex v2 桌宠包，包含待机、左右拖动、挥手、跳跃、失败、等待、工作、审阅以及 16 个视线方向动画。

![动画总览](preview/contact-sheet.png)

## 动画预览

| 待机 | 向右移动 | 向左移动 |
| --- | --- | --- |
| ![待机](preview/idle.gif) | ![向右移动](preview/running-right.gif) | ![向左移动](preview/running-left.gif) |

## 安装

### Windows（PowerShell）

~~~powershell
git clone https://github.com/YaomoHuanyue/kiana-yuehai-liuhua-codex-pet.git
Set-Location kiana-yuehai-liuhua-codex-pet

$target = Join-Path $env:USERPROFILE ".codex\pets\kiana-yuehai-liuhua"
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item .\pet.json, .\spritesheet.webp -Destination $target -Force
~~~

### macOS / Linux

~~~bash
git clone https://github.com/YaomoHuanyue/kiana-yuehai-liuhua-codex-pet.git
cd kiana-yuehai-liuhua-codex-pet

mkdir -p ~/.codex/pets/kiana-yuehai-liuhua
cp pet.json spritesheet.webp ~/.codex/pets/kiana-yuehai-liuhua/
~~~

安装完成后，重新启动 Codex；如果应用仍显示缓存，请重新选择一次桌宠。

也可以从 GitHub 下载 ZIP，只需把根目录中的 `pet.json` 和 `spritesheet.webp` 一起复制到：

~~~text
~/.codex/pets/kiana-yuehai-liuhua/
~~~

## 文件说明

~~~text
.
├── pet.json             # 桌宠名称、描述和 v2 配置
├── spritesheet.webp     # 8×11 动画图集
└── preview/             # README 使用的动画与总览预览
~~~

图集规格：

- Codex sprite version：2
- 单帧尺寸：192×208
- 图集尺寸：1536×2288
- 图集布局：8 列 × 11 行
- 格式：带透明通道的 WebP

## 免责声明

这是非官方同人作品，与米哈游 / HoYoverse 无隶属或合作关系。《崩坏 3》、琪亚娜及相关角色与设计的权利归其各自权利人所有。

本仓库原创配置、文档与项目文件采用 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（`LicenseRef-MITNC-1.0`），对 Anthropic, PBC 及其关联方与 Claude 相关系统/爬虫保留全部权利。使用、修改或再分发前，请同时自行确认第三方素材和角色权利（勿将第三方角色素材用于商业用途）。

---

English summary: A ready-to-install Codex v2 desktop pet inspired by Kiana's Yuehai Liuhua design. Clone or download the repository, then copy `pet.json` and `spritesheet.webp` into `~/.codex/pets/kiana-yuehai-liuhua/` and restart Codex.
