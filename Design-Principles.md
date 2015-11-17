# AMDL Design Principles

## 1. AMDL is Markdown.

If it produces unexpected results when rendered on GitHub, it's broken, _but not the other way around_.

### Example:

* [](Strikethrough)

## 2. Don't reinvent the wheel.

If it works for [Pandoc](http://pandoc.org/README.html#pandocs-markdown), it'd probably be good enough for AMDL, _except where such syntax would conflict with Principle 1_.

### Example:

* [](Definition-List)

## 3. Avoid HTML wherever possible.

AMDL must protect its users from the perils of markup, _as long as such protection does not conflict with Principle 1 or Principle 2_.

### Example:

* [](MAML-LegacyUnderline)

[gollum]: https://github.com/gollum/gollum "gollum on GitHub"
[Pandoc]: http://pandoc.org/README.html#pandocs-markdown "Pandoc's Markdown"