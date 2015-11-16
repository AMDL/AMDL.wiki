# AMDL Design Principles

## 1. AMDL is Markdown.

If it produces unexpected results when rendered on GitHub, it's broken.

## 2. Don't reinvent the wheel.

If it works for [Pandoc](http://pandoc.org/README.html#pandocs-markdown), it'd probably be good enough for AMDL, except where such syntax would conflict with Principle 1.

## 3. Avoid HTML wherever possible.

See Principle 1. Markdown was invented to ease the pain of HTML. AMDL must protect its users from the perils of markup, as long as such protection does not conflict with Principle 1 or Principle 2.