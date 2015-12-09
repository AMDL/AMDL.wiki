# AMDL to MAML Converter

This topic describes the AMDL to MAML Converter, a.k.a. ``amdl2maml``.

## Goal

Provide a means of feeding AMDL topics into existing tools (i.e., SHFB).

## Building

Dependencies are:

### Converter

1. Metadata (TBD).
1. [CommonMark.NET].
1. [PCLStorage].

### Converter.Console

1. [PCLStorage] targeting .NET Framework.
1. Ditto.CommandLine (TBD).

## Status

### Topic Types

1. [](Empty-Topic)
1. [](General-Topic)
1. [](Glossary-Topic)
1. [](How-To-Topic)
1. [](Orientation-Topic)

### Entities

1. Sections and subsections, including _See Also_.
1. Topic and section outlines from setext-style headers.
1. Topic summaries and introductions.
1. Paragraphs, quotes and soft and hard line breaks.
1. Ordered, bulleted and unbulleted lists.
1. [Alerts](Alert) and [containers](Container).
1. [Fenced](Fenced-Code) and [indented](Indented-Code) code blocks.
1. [Commands](Indented-Code#command), including [parameters](Indented-Code#command-parameters) and [switches](Indented-Code#command-switches).
1. [Inline code](Inline-Code).
1. Inline internal, local and [code](Code-Links) links.
1. Inline URI and email links.
1. [Block](Block-Image) and [inline](Inline-Image) images.
1. Ordinary [weak](Ordinary-Weak-Emphasis) and [strong](Ordinary-Strong-Emphasis) emphases.
1. Special [weak](Special-Weak-Emphasis) and [strong](Special-Strong-Emphasis) emphases.
1. [math](Math) and [new term](New-Term).
1. [](Subscript) and [](Superscript).
1. Block and inline HTML.

The following is an **incomplete** list of missing entities:

1. Table.
1. [](Definition-List).

Ideally, ``amdl2maml`` should produce an SHFB project without human intervention. Right now it can only read/write the content layout XML.

## Notice

    Copyright © Dmitry Shechtman 2015

    Licensed under the Apache License, Version 2.0 (the "License").
    You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

## See Also

### Other Resources
[](maml2amdl)
[](Tools)

[amdl2maml on GitHub]: https://github.com/AMDL/amdl2maml
[CommonMark.NET]: https://github.com/AMDL/CommonMark.NET "AMDL fork of CommonMark.NET"
[PCLStorage]: https://github.com/AMDL/PCLStorage "AMDL fork of PCLStorage"