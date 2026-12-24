![Bid Writing](cover.png)

[简体中文](../README.md) · [Worked example](../examples/README.md) · [Agent instructions](../SKILL.md)

# Trace each bid response back to the tender

This skill helps teams write and review Chinese technical bids. It connects the original clause to a response section, supporting material and a way to verify what was promised.

## One clause, two obligations

A fictional requirement asks users to view alert records and administrators to configure thresholds. The manual only shows a list of alerts.

| Obligation | Evidence | Decision |
| --- | --- | --- |
| View records | A screenshot of the list | Describe the visible records |
| Configure thresholds | No settings or permission evidence | Request evidence before making a commitment |

Keep evidence requests in a separate internal note. Confirmed deviations and required declarations still belong in the prescribed submission documents.

## Try a review

The [Skills CLI](https://github.com/vercel-labs/skills) requires Node.js 22.20+.

```sh
npx skills add yewanstar/bid-writing -a codex
```

Provide the tender, applicable lot, latest draft and product evidence.

> Use $bid-writing to review the technical response for lot 2. Leave the draft unchanged. Map each applicable clause to the exact response section and supporting material. Flag missing actions, unsupported claims and conflicting numbers.

## Check exception paths

![A requirements process with separate review and testing loops](../examples/images/需求管理流程.png)

A failed review sends a requirement back for clarification. A failed test sends it back for repair and retesting. The [Chinese example](../examples/README.md) shows how to describe both paths in prose.

[Input guide](../references/usage.md) · [Clause interpretation](../references/requirements.md) · [Package scope](../PORTABILITY.md). Supply your own documents, editing tools and WPS integration for native layout checks.

---

**Yewanstar**　[Travel](https://github.com/yewanstar/travel-site-kit) · [Presentations](https://github.com/yewanstar/client-ppt-workflow) · [Slide reconstruction](https://github.com/yewanstar/ppt-image-hybrid-rebuild) · **Bids** · [Document search](https://github.com/yewanstar/read-local-documents) · [Reading journal](https://github.com/yewanstar/reading-journal-workflow)
