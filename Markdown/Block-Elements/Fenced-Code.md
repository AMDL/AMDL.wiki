This topic details the AMDL syntax and semantics of [fenced code](@fenced-code) blocks.

Fenced Code
===========

## Function

TBD

## Syntax

Two fenced code block syntaxes are defined:

### 1. [Backtick Code Block](@Backtick-Code-Block):

   1. a line consisting of

      1. _n_ `` ` `` (_backtick_) characters, where _n_ ≥ 3, followed by,
	  2. optionally, a _language_ value, followed by,
	  3. optionally, an attribute enclosure;

   2. _fenced code_, consisting of any number of lines, where each line

      1. does *not* start with _l_ `` ` `` characters where _l_ ≥ _n_;

   3. a line starting with _m_ `` ` `` characters where _m_ ≥ _n_.

### 2. [Tilde Code Block](@Tilde-Code-Block):

   1. a line consisting of
   
      1. _n_ `~` (_tilde_) characters, where _n_ ≥ 3, followed by,
	  2. optionally, a _language_ value, followed by,
	  3. optionally, an attribute enclosure;

   2. _fenced code_, consisting of any number of lines, where each line

      1. does *not* start with _l_ `~` characters where _l_ ≥ _n_;

   3. a line starting with _m_ `~` characters where _m_ ≥ _n_.

## Example

~~~~AMDL
``` First example
Backtick code block
```

~~~ Second example
Tilde code block
~~~
~~~~

## Example Output

``` First example
Backtick code block
```

~~~ Second example
Tilde code block
~~~

## Attributes

_Fenced code attributes_ maybe specified using the following syntax:

	{#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
  - a string value used for resolving links to the block.
    If no value is specified, a unique identifier will be derived from:

	1. the value of the [title](#title) attribute, or
	1. the value of the [language](#language) attribute, or
	1. `code`.

### _`class`_
  - any of the following:

    * _`language`_ - equivalent to specifying `language="`_`language`_`"`.
    * `command` - the content will be rendered as a _command_ (no inner formatting allowed).
	* `noRegionMarkers` - equivalent to specifying `noRegionMarkers="true"`.
    * `numberLines` - equivalent to specifying `numberLines="true"`.
	* `keepSeeTags` - equivalent to specifying `keepSeeTags="true"`.

### `language`
  - one of the following:

    * `C`
    * `C++` or `cpp`
    * `C#` or `CSharp`
    * `F#` or `FSharp`
    * `JavaScript` or `js`
    * `HTML` or `XML` or `XSL`
    * `PowerShell`
    * `Python`
    * `SQL`
    * `VB.NET`

	If no value is specified, the trailing content of the block's opening line shall be used.

### `title`
  - a string value to be used as the block's caption.
    If no value is specified, the value of the `language` attribute shall be used.

### `source`
  - a string value specifying the path to the file the code block's content should be extracted from.
    If a value is specified, the code block's contents shall be ignored.

### `region`
  - a string value specifying the name of the region the code block's content should be extracted from.
    If no value is specified, the entire file contents shall be imported.

### `noRegionMarkers`
  - a Boolean value indicating whether the `#region` and `#endregion` tags should be excluded from the extracted content.
    If no value is specified, the `#region` and `#endregion` tags shall be included.

### `tabSize`
  - an integer value specifying the number of spaces that will be used for replacing tab characters in the code block.
    If 0 or no value is specified, the language's default shall be used.

### `numberLines`
  - a Boolean value indicating whether the lines in the code block should be numbered.
    If no value is specified, the line numbers shall be excluded.

### `outlining`
  - a Boolean value indicating whether `#region` and `#if` blocks should be collapsible.
    If no value is specified, region outlining shall be disabled.

### `keepSeeTags`
  - a Boolean value indicating whether `see` tags should be rendered as clickable links.
    If no value is specified, the `see` tags shall be rendered as literal text.

## Nested Code Blocks

One or more [nested code blocks](@nested-code-blocks) may be included in a fenced code block by using a different delimiter
(i.e., tildes if backticks were used in the enclosing block, and vice versa).
This allows importing code from multiple sources/regions into a single code block.

:::
No nesting beyond a single level is permitted.
:::

### Example

````AMDL
```C#
~~~{source="Class1.cs"}
~~~
~~~{source="Class2.cs"}
~~~
```
````

### Example Output

```C#
~~~{source="Class1.cs"}
~~~
~~~{source="Class2.cs"}
~~~
```

## Differences from PM

1. Nested code blocks are undefined in PM.
1. Blank lines before or after fenced code block are not mandatory.
1. The `startFrom` attribute is unsupported.
1. [PM] refers to tilde code blocks as _fenced code blocks_, while _backtick code blocks_ are interpreted as a distinct element.
   In practice, there are no syntactic or semantic differences between PM and AMDL.

## amdl2maml Support

Partial, pending parser modification.

### Limitations

1. Attributes are unsupported.
1. Nested code blocks are unsupported.

## See Also

### Other Resources
[](MAML-Code)
[](Indented-Code)
[](Block-Elements)

[PM]: http://pandoc.org/README.html#fenced-code-blocks "Pandoc's Markdown: Fenced Code Blocks"