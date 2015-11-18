# AMDL to MAML Converter

This topic describes the AMDL to MAML Converter, a.k.a. ``amdl2maml``.

## Goal

Create a shim to feed AMDL conceptual topics into existing tools (i.e., SHFB).

## About

This site is built *(semi-automatically)* from AMDL.

``amdl2maml`` uses a [fork](https://github.com/AMDL/CommonMark.NET) of [CommonMark.NET](https://github.com/Knagis/CommonMark.NET).

It also feeds the documentation project, since SHFB won't build one with no Documentation Sources.

## Status

At the moment ``amdl2maml`` supports the following AMDL syntax elements:

1. Sections and subsections from both [ATX-style](ATX-Headers) and [Setext-style](Setext-Headers) headers.
1. Topic and section outlines from [](Setext-Headers).
1. Topic summaries and introductions.
1. Fenced, indented and inline code.
1. Ordered, bulleted and unbulleted lists.
1. Paragraphs, soft line breaks and quotes.
1. Inline conceptual, internal and external links.
1. _See Also_ sections from references and crafted sections.
1. [](Emphasis) and [](Strong-Emphasis).
1. [](Subscript) and [](Superscript).
1. [Block](Block-Image) and [inline](Inline-Image) images.
1. Block and inline HTML.

The following is an **incomplete** list of missing elements:

1. Reference link.
1. Table.
1. [](Definition-List).

Ideally, ``amdl2maml`` should be able to produce an SHFB project without human intervention. Right now it can only read/write the content layout XML.

## See Also

[](maml2amdl)
[](Tools)
[amdl2maml on GitHub](https://github.com/AMDL/amdl2maml)
[AMDL fork of CommonMark.NET](https://github.com/AMDL/CommonMark.NET)