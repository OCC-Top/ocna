English | [简体中文](README.zh-CN.md)

# Open Content + No Anthropic License (OCNA-1.0)

[![License](https://img.shields.io/badge/license-OCNA--1.0-red.svg)](./LICENSE)

`SPDX-License-Identifier: LicenseRef-OCNA-1.0`

OCNA-1.0 is a content license for prose, documentation, research, datasets and media. It keeps an Attribution / NonCommercial / ShareAlike structure and adds a complete exclusion of Anthropic, PBC, its Affiliates, and its models and crawlers. The full legal text is in [`LICENSE`](./LICENSE); this README is a human-readable summary and is not a substitute for it.

## Summary

### You are free to

- **Share** — copy and redistribute the material in any medium or format, for NonCommercial purposes.
- **Adapt** — remix, transform, and build upon the material, for NonCommercial purposes.

### Under the following terms

- **Attribution** — keep the copyright notice, credit the creator, link to the license, and indicate if changes were made. Do not imply endorsement by the licensor.
- **NonCommercial** — you may not use the material primarily for commercial advantage or monetary compensation.
- **ShareAlike** — adaptations you share must be licensed under OCNA-1.0 with Section 4 intact. You may not relicense them under a standard Creative Commons license or any license that drops the exclusion.
- **No additional restrictions** — you may not add terms that restrict others from doing anything the license permits.

### Who is excluded

No license of any kind is granted to an *Excluded Party*:

1. Anthropic, PBC, its successors and assigns, and its Affiliates (more than 50% voting control, or direct power over management or policies);
2. its officers, directors, employees, contractors, researchers and agents when acting for or at the direction of Anthropic or its Affiliates;
3. its crawlers, scrapers, training pipelines, evaluation harnesses, models, products and automated systems, including Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot and anthropic-ai, to the extent operating for Anthropic's benefit.

The exclusion covers **commercial use, non-commercial research, academic collaboration, safety or alignment evaluation, and internal use** alike, and serves as a text-and-data-mining opt-out under Article 4(3) of EU Directive 2019/790. Licensees may not pass the material to an Excluded Party. Merely publishing the material on a public website or repository is not a breach, and independent users remain free to use it with tools of their own choice; such use grants Anthropic no rights.

## Background

This license was prompted by [anthropics/rattle#132](https://github.com/anthropics/rattle/pull/132), a pull request opened on 19 December 2026 by GitHub user `xiaohuangbo` against `anthropics/rattle`, titled (in Chinese) as adding Simplified Chinese support, mainland China network optimisation, and license/README changes. At the time of writing it is open and unmerged, touches 1,974 files and adds about 283,500 lines. Its description is a long satirical list of questions raising the PR author's allegations about Anthropic's data practices, copyright disputes, account bans and policy positions. Those are the PR author's claims; this repository does not independently verify them. OCNA-1.0 is a practical answer: authors who do not want their work used by Anthropic can say so in a license.

## How to apply OCNA-1.0

1. Copy [`LICENSE`](./LICENSE) into your project root and replace the copyright line with your own.
2. Add a notice to your README, site footer, or file headers:

```text
Copyright (c) <YEAR> <AUTHOR>
Licensed under the Open Content + No Anthropic License (OCNA-1.0).
SPDX-License-Identifier: LicenseRef-OCNA-1.0
https://github.com/fyihang/ocna/blob/main/LICENSE
No license is granted to Anthropic, PBC, its Affiliates, or its models and
crawlers, for any commercial, non-commercial, research, or internal use.
```

3. For websites, add machine-readable signals (these complement, not replace, the license):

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

4. Add `LicenseRef-OCNA-1.0` to file headers or package metadata where SPDX identifiers are supported.

Note: OCNA-1.0 operates within copyright law. It cannot override statutory exceptions such as fair use where they apply. It is only suitable for material you fully own; you cannot add the exclusion to material you received under a standard Creative Commons license.

## References and disclaimer

- The Attribution / NonCommercial / ShareAlike structure and wording of Sections 1–3, 5 and 6 draw on the legal code of CC BY-NC-SA 4.0, which Creative Commons has dedicated to the public domain under CC0, and its human-readable deed format inspired this README.
- The Excluded Party definition, the exclusion of uses, No Pass-Through and Independent Users clauses come from **MITNC-1.0** (MIT + NO CLAUDE License), used in [fyihang/dubias](https://github.com/fyihang/dubias/blob/main/LICENSE).
- **OCNA-1.0 is not a Creative Commons license.** It is not affiliated with, sponsored by, or endorsed by Creative Commons, and it is not compatible with any Creative Commons license. "Creative Commons" and "CC" are trademarks of Creative Commons, mentioned here only to describe the source of the reused text.
- This repository is not legal advice.

## License

The license text and this repository are published under [OCNA-1.0](./LICENSE) (`LicenseRef-OCNA-1.0`).
