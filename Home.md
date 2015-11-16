# AMDL

## Goal

Combine the power of Sandcastle with the elegance of Markdown.

## Design Principles

1. AMDL is Markdown
2. Don't reinvent the wheel
3. Avoid HTML wherever possible

Detailed [here](Design-Principles).

## Roadmap

* [Map MAML to AMDL](MAML)
* [Convert AMDL to MAML](amdl2maml)
* [Convert MAML to AMDL](maml2amdl)
* Fork BuildAssembler into an AMDL BuildAssembler
* Have SHFB adopt the AMDL BuildAssembler
* Have SHFB drop support for the MAML BuildAssembler
* Watch MAML die and piss on its grave

## Which Sandcastle?

[SHFB], a.k.a SHFB.

## Which Markdown?

[GFM], a.k.a. GFM, with [some extensions and restrictions](Markdown).

## Why AMDL?

AMDL is acronym for Assistance Markdown Language. It's the bastard child of MAML and MD.

  <dl>
    <dt>Why not MAMDL?</dt>
    <dd>It isn't created by Microsoft.</dd>
    <dt>Why not AML?</dt>
    <dd>That's the MAML file extension.</dd>
    <dt>Why not AMD?</dt>
    <dd>That one's taken as well.</dd>
    <dt>Isn't AMDL also taken?</dt>
    <dd>Advanced Micronic Devices Ltd. are hardly competition.</dd>
  </dl>

**Note:** The preceding section is embedded HTML. It should be changed to a MAML definition list.

**Note:** This and the preceding note should be changed to MAML alerts.

[SHFB]: http://github.com/EWSoftware/SHFB "Sandcastle Help File Builder"
[GFM]: https://help.github.com/articles/github-flavored-markdown/ "GitHub Flavored Markdown"
