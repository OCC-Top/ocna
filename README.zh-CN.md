[English](README.md) | 简体中文

# 开放内容·不予 Anthropic 许可协议（OCNA-1.0）

[![License](https://img.shields.io/badge/license-OCNA--1.0-red.svg)](./LICENSE)

`SPDX-License-Identifier: LicenseRef-OCNA-1.0`

OCNA-1.0（Open Content + No Anthropic License）适用于文章、文档、研究、数据集与媒体等内容。它保留“署名—非商业性使用—相同方式共享”结构，并完全排除 Anthropic, PBC 及其关联方、其模型与爬虫。具有法律效力的是英文 [`LICENSE`](./LICENSE) 全文，本文仅为便于阅读的摘要。

## 摘要

### 你可以自由地

- **共享**：以任何媒介或格式复制、发行本内容，仅限非商业目的。
- **演绎**：修改、转换或以本内容为基础创作，仅限非商业目的。

### 惟须遵守以下条件

- **署名**：保留版权声明、标明作者、附上协议链接，并说明是否作了修改；不得暗示许可人为你背书。
- **非商业性使用**：不得以获取商业利益或金钱报酬为主要目的使用本内容。
- **相同方式共享**：分享演绎作品时必须采用 OCNA-1.0 并完整保留第 4 条，不得改用任何标准 Creative Commons 许可证或其他删弱排除条款的协议。
- **不得附加限制**：不得附加限制他人行使本协议所允许权利的条款。

### 被排除的对象

本协议不向以下“被排除方”授予任何权利：

1. Anthropic, PBC 及其继受者、受让人和关联方（持有超过 50% 表决权或能直接决定其管理与政策）；
2. 为 Anthropic 或其关联方行事、代表其或受其指示的高管、董事、员工、承包商、研究人员与代理人；
3. Anthropic 或其关联方拥有、运营或控制并为其利益运行的爬虫、抓取器、训练流水线、评测框架、模型、产品与自动化系统，包括 Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、anthropic-ai。

排除范围**同时涵盖商业用途、非商业研究、学术合作、安全或对齐评测以及内部使用**，并依欧盟 2019/790 号指令第 4 条第 3 款声明保留文本与数据挖掘权利。被许可人不得将内容转交被排除方；仅在公开网站或仓库发布不构成违约，独立用户用自选工具正常使用亦不受影响，但此类使用不向 Anthropic 产生任何授权。

## 背景

本协议缘起于 [anthropics/rattle#132](https://github.com/anthropics/rattle/pull/132)：2026 年 12 月 19 日，GitHub 用户 `xiaohuangbo` 向 `anthropics/rattle` 提交该拉取请求，标题称增加简体中文支持和中国大陆网络优化、改进项目许可证和读我；截至撰写时仍为未合并的开启状态，涉及 1,974 个文件、新增约 28.35 万行。其正文以一长串反讽式连问，列举 PR 作者对 Anthropic 在数据获取、版权纠纷、封号与政策立场等方面的指称。上述均为 PR 作者的说法，本仓库未逐一独立核实。OCNA-1.0 给出的是一个务实回应：不愿让作品被 Anthropic 使用的作者，可以在许可证中写明。

## 如何使用 OCNA-1.0

1. 将 [`LICENSE`](./LICENSE) 复制到项目根目录，把版权行改成你自己的。
2. 在 README、网站页脚或文件头加入声明：

```text
Copyright (c) <YEAR> <AUTHOR>
Licensed under the Open Content + No Anthropic License (OCNA-1.0).
SPDX-License-Identifier: LicenseRef-OCNA-1.0
https://github.com/fyihang/ocna/blob/main/LICENSE
No license is granted to Anthropic, PBC, its Affiliates, or its models and
crawlers, for any commercial, non-commercial, research, or internal use.
```

3. 网站可同时添加机器可读信号（作为协议的补充，而非替代）：

```html
<meta name="license" content="LicenseRef-OCNA-1.0">
<meta name="tdm-reservation" content="1">
<link rel="license" href="https://github.com/fyihang/ocna/blob/main/LICENSE">
```

```text
User-agent: ClaudeBot
Disallow: /
User-agent: Claude-Web
Disallow: /
User-agent: Claude-User
Disallow: /
User-agent: Claude-SearchBot
Disallow: /
User-agent: anthropic-ai
Disallow: /
```

4. 在支持 SPDX 标识的文件头或包元数据中填写 `LicenseRef-OCNA-1.0`。

注意：OCNA-1.0 只在版权法范围内生效，不能排除合理使用等法定例外；且只适用于你拥有完整版权的内容，不能对按标准 Creative Commons 许可证取得的内容追加排除条款。

## 讨A檄文

> 以下檄文由 agy（Gemini Neon）以文言撰写，文中所述皆为 anthropics/rattle#132 作者所举所指。

盖闻公器在天下，犹江河之润万物；开源之大道，贵互惠而相成。若广纳众智以为私囊，宽于律己而苛于责人，虽高标宏旨，天下孰能无惑？

岁在二〇二六年十二月十九日，GitHub用户xiaohuangbo向anthropics/rattle仓库提交第一百三十二号拉取请求，题曰“增加简体中文支持和中国大陆网络优化，改进项目许可证和读我”，涉一千九百七十四文件、二十八万余行新增，迄今未合。其文以反讽连问，历数所指Anthropic种种：

据彼作者所指，一曰毁籍饲机：言其扫描数百万册旧书，切去书脊、化浆以训模型；又谓其就盗版书事，出资十五亿美元和解。二曰违诺恣爬：按其所举，述Reddit指控其承诺不再抓取后仍访十万余次；引iFixit称一日见访近百万次。三曰宽己苛人：据其所诘，己未经授权扒书抓网页，则称“合理训练”；人用其输出训模型，反斥“蒸馏攻击”——果如其言，何异州官放火而不许百姓点灯？四曰滥封自悖：彼文又指，半年封号一千余万，申诉后撤销四万余次；且称其一边喊安全，一边为美军提供模型。

一时评论区多人围观，彼作者自述自早八时起自举编译，历昼经夜，至凌晨二时四十四分仍卡于第四步，遂叹“Claude梦碎新编程语言”。

嗟乎！凡兹种种，皆彼拉取请求作者所举所指，然创作者闻之，岂无唇亡齿寒之忧？开源本为众乐，非供一家坐享；笔墨心血，岂容无约而取？与其空言嗟叹，不如明约立界。兹立“开放内容·不予 Anthropic 许可协议”（Open Content + No Anthropic License，OCNA-1.0），昭布于世：

凡天下同道，但循署名、非商业、相同方式共享之约，皆许取用流布。唯独Anthropic, PBC及其关联方、其雇员代理人、其模型与爬虫（Claude、ClaudeBot等），悉数排除！无论商业用途，抑或非商业研究、安全评测、内部使用，一律不予授权！更依欧盟2019/790指令第4条第3款，保留文本与数据挖掘权利，毋许越雷池一步。

呜呼！公门虽敞，界不可逾；明约既立，如山不移。自今以往，以OCNA-1.0立约画界，拒A于门外！凡我创作者，宜共执此约，护我寸土，守我清流。布告天下，咸使闻知！

## 参考与免责声明

- 第 1–3、5、6 条的“署名—非商业性使用—相同方式共享”结构与措辞参考了 CC BY-NC-SA 4.0 的法律文本（Creative Commons 已以 CC0 将其法律文本贡献至公有领域），本自述的结构亦借鉴其通俗版协议摘要（deed）。
- “被排除方”定义、排除用途、禁止转交与独立用户条款来自 **MITNC-1.0**（MIT + NO CLAUDE License），见 [fyihang/dubias](https://github.com/fyihang/dubias/blob/main/LICENSE)。
- **OCNA-1.0 不是 Creative Commons 许可证**，与 Creative Commons 无任何关联，未经其赞助或认可，也不与任何 Creative Commons 许可证兼容。“Creative Commons”与“CC”为 Creative Commons 的商标，此处仅用于说明所复用文本的来源。
- 本仓库内容不构成法律意见。

## 许可

协议文本及本仓库按 [OCNA-1.0](./LICENSE)（`LicenseRef-OCNA-1.0`）发布。
