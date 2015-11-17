# AMDL

## Goal

Combine the power of Sandcastle with the elegance of Markdown.

## Design Principles

1. AMDL is Markdown.
2. Don't reinvent the wheel.
3. Avoid HTML wherever possible.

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

[Pandoc], a.k.a. PM, with [extensions, restrictions, and interpretations](Markdown).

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
    <dt>Wasn't it something I studied in college?</dt>
    <dd>Nope, you'd need L<sub>A</sub>T<sub>E</sub>X for <a href="https://en.wikipedia.org/wiki/Amdahl%27s_law" target="_blank">that</a>.</dd>
  </dl>

**Note:** The preceding section is embedded HTML. It should be changed to a [](Definition-List).

**Note:** This and the preceding note should be changed to alerts.

[SHFB]: http://github.com/EWSoftware/SHFB "Sandcastle Help File Builder"
[Pandoc]: http://pandoc.org/README.html "Pandoc's Markdown"
