<div align="center">

<a href="https://lithomd.tech">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/litho-wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/litho-wordmark.svg">
    <img alt="Litho" src="./assets/litho-wordmark.svg" width="220">
  </picture>
</a>

### Write Markdown. Publish LaTeX-grade PDFs.

A template-driven Markdown-to-LaTeX publishing ecosystem with statically vetted templates and lossless PDF source recovery.

[Website](https://lithomd.tech) · [Docs](https://docs.lithomd.tech) · [Editor](https://editor.lithomd.tech) · [Marketplace](https://marketplace.lithomd.tech) · [Template Registry](https://github.com/Litho-MD/litho-registry)

</div>

---

## Why Litho

Authors write clean, portable Markdown with **zero raw TeX** in content files, while template maintainers define layout, typography, and institutional styling declaratively. Every compiled PDF embeds its original Markdown source and template metadata in XMP so documents remain editable forever:

$$
\text{Extract}\big(\text{Build}(M, T)\big) \equiv M
$$

## The Three-Tier Dialect

| Tier | Scope | Capabilities |
| :--- | :--- | :--- |
| **Tier 1** | CommonMark Baseline | Headings, lists, blockquotes, fenced code blocks, links, images, and inline formatting |
| **Tier 2** | Technical Extensions | Labeled equations, `[#id]` cross-references, `xltabular` tables, `> [!NOTE]` alerts, `[[Ctrl+K]]` keycaps, `:::columns`, `:::figure` |
| **Tier 3** | Template Shortcodes | Typed frontmatter fields and custom `:::block` / `{{inline}}` components declared in `schema.json` |

```markdown
---
template: io.github.litho-md.template-uet-thesis
title: "Reproducible Technical Publishing"
---

# System Architecture

See [#eq:roundtrip] and [#fig:pipeline].

$$ {#eq:roundtrip}
\text{Extract}\big(\text{Build}(M, T)\big) \equiv M
$$

:::figure src="pipeline.pdf" caption="Litho pipeline" width="75%" label="fig:pipeline"
:::
```

## Repositories

| Repository | Description |
| :--- | :--- |
| [**`litho`**](https://github.com/Litho-MD/litho) | Core 3-tier Markdown-to-LaTeX interpreter, template binder, static security validator, sandboxed build worker, and XMP source recovery pipeline |
| [**`litho-web`**](https://github.com/Litho-MD/litho-web) | Unified Next.js web platform serving [`lithomd.tech`](https://lithomd.tech), [`docs.lithomd.tech`](https://docs.lithomd.tech), [`editor.lithomd.tech`](https://editor.lithomd.tech), and [`marketplace.lithomd.tech`](https://marketplace.lithomd.tech) |
| [**`litho-registry`**](https://github.com/Litho-MD/litho-registry) | Public JSON template registry with automated schema validation, static LaTeX security scanning, and issue-driven publishing |
| [**`uet-fyp-docs`**](https://github.com/Litho-MD/uet-fyp-docs) | Project proposal, software design document, and academic deliverables |

## Publish a Template

A Litho template is a public GitHub repository identified by its reverse-DNS ID (`io.github.<owner>.<repo>`):

```text
my-template/
├── manifest.json       # Name, semver version, and description
├── template/main.tex   # Declarative LaTeX entrypoint containing {{body}}
├── schema.json         # Optional typed frontmatter fields and Tier-3 shortcodes
├── assets/             # Optional logos, fonts, or figures
└── preview.png         # Optional rendered first-page preview
```

Templates are statically checked against forbidden TeX primitives (`\write18`, `\ShellEscape`, file I/O, Lua execution, `\catcode`) and a vetted CTAN package allowlist before listing. To publish yours, open a submission issue in [**`Litho-MD/litho-registry`**](https://github.com/Litho-MD/litho-registry/issues/new/choose).
