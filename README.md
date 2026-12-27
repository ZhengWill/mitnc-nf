# MIT + NO CLAUDE + NO FEE License (`MITNC-NF-1.0`)

[![License: MITNC-NF-1.0](https://img.shields.io/badge/License-MITNC--NF--1.0-blue.svg)](./LICENSE)

**Free for everyone except Anthropic — and nobody may charge for it.**

`MITNC-NF-1.0` is a source-available license created by **ZhengWill** on
**27 December 2026**. It builds on
[MITNC-1.0](https://github.com/the-shop/mitnc) ("MIT + NO CLAUDE License",
by The Shop) and adds one rule of its own: the **No Fee** condition.

> 中文一句话：除 Anthropic（Claude 公司）外人人可免费使用、修改、分发；
> 但任何人不得就本作品收费——不能卖、不能收费托管/订阅、不能收费部署/运维/支持。
> 个人、研究、教育、公司内部免费使用都可以。

## The two rules

1. **NO CLAUDE.** No rights of any kind are granted to Anthropic, PBC, its
   affiliates, personnel acting for it, or Anthropic-operated systems
   (including Claude and Claude Code). This includes an express opt-out from
   text and data mining. Nobody may knowingly provide the work to them.
2. **NO FEE.** Nobody may charge any fee or other consideration for the
   work, a derivative, access to it, or a product/service whose value is
   substantially derived from it — no selling copies, no paid hosting or
   subscriptions, no paywalled access, no charging for deployment,
   operation, or support.

Everything else follows MIT-style terms: use, copy, modify, merge, publish,
distribute, and sublicense, provided the copyright notice, this license, the
NO CLAUDE exclusion, and the NO FEE condition travel with every copy and
derivative.

## How is this different?

| License | Anthropic excluded | Charging allowed | Company-internal free use |
| --- | --- | --- | --- |
| MIT | No | Yes | Yes |
| MITNC-1.0 | Yes | Yes | Yes |
| MITNC-NC-1.0 (noncommercial variants) | Yes | No | Generally no |
| **MITNC-NF-1.0 (this license)** | **Yes** | **No** | **Yes** |

`NF` means **No Fee**, not noncommercial. A company may use the work
internally for free; what it may not do is charge anyone for the work or for
services built substantially on it.

## How to apply (30 seconds)

Copy the canonical text into your repository root as `LICENSE` and replace
the copyright line with your own:

```bash
curl -fsSL https://raw.githubusercontent.com/ZhengWill/mitnc-nf/main/versions/MITNC-NF-1.0/LICENSE -o LICENSE
# then edit: Copyright (c) [year] [copyright holder]
```

Where a custom SPDX expression is supported, identify it as
`LicenseRef-MITNC-NF-1.0`. GitHub will display the license as "Other" — that
is expected for a custom source-available license.

Only apply it to work you own or have permission to relicense. Do not remove
third-party license notices from other people's code.

## FAQ

**Can my company use it internally?**
Yes, free of charge. The ban is on charging, not on commercial organizations
existing.

**Can I sell support, hosting, or a subscription around it?**
No. Charging for deployment, operation, support, hosting, subscriptions, or
access is exactly what the No Fee condition prohibits.

**Can I use Claude on code under this license?**
The license grants Anthropic no rights and bars knowingly providing the work
to an Excluded Party. Read Section 2 of the [LICENSE](./LICENSE) before
sending covered code to Anthropic-operated services.

**Is this open source?**
No. It is source-available. The Open Source Definition forbids
discrimination against persons or groups, and this license names a company
and forbids charging.

**What happens if someone breaks the rules?**
Their rights terminate automatically, without affecting compliant downstream
recipients. Section 2 also contains a limited cure provision for
inadvertent breaches.

## Origin and attribution

- Base license: MITNC-1.0, "MIT + NO CLAUDE License", Copyright (c) 2026
  The Shop — https://github.com/the-shop/mitnc
- No Fee condition and the `MITNC-NF-1.0` name: ZhengWill, 27 December 2026.
- Canonical frozen text: [`versions/MITNC-NF-1.0/LICENSE`](./versions/MITNC-NF-1.0/LICENSE)

This repository is not legal advice. Whether any custom license is
enforceable in a given jurisdiction is for a qualified lawyer to say.
