---
link: https://asciidoctor.org/
byline: Authors
excerpt: A comprehensive and user-friendly publishing toolchain for the AsciiDoc
  writing format. Converts AsciiDoc to HTML5, DocBook, PDF, and other formats.
tags:
  - slurp/Asciidoctor
  - slurp/AsciiDoc
  - slurp/AsciidoctorJ
  - slurp/Asciidoctor-js
  - slurp/documentation
  - slurp/lightweight-markup
  - slurp/Opal
slurped: 2026-12-03T07:02
title: A fast, open source text processor and publishing toolchain for
  converting AsciiDoc content to HTML5, DocBook, PDF, and other formats.
---

If the Asciidoctor gem installed successfully, the `asciidoctor` command line interface (CLI) will be available on your PATH. To verify it’s available, run the following in your terminal:

$ asciidoctor --version

You should see information about the Asciidoctor version and your Ruby environment printed in the terminal.

Asciidoctor 2.0.26 [https://asciidoctor.org]
Runtime Environment (ruby 3.0.1p64 [x86_64-linux]) (lc:UTF-8 fs:UTF-8 in:UTF-8 ex:UTF-8)

### [](https://asciidoctor.org/#command-line-interface-cli)Command line interface (CLI)

The `asciidoctor` command allows you to invoke Asciidoctor from the command line (i.e., a terminal).

The following command converts the file README.adoc to HTML and saves the result to the file README.html in the same directory. The name of the generated HTML file is derived from the source file by changing its file extension to `.html`.

$ asciidoctor README.adoc

You can control the Asciidoctor processor by adding various flags and switches, which you can learn about using:

$ asciidoctor --help

For instance, to write the file to a different directory, use:

$ asciidoctor -D output README.adoc

The `asciidoctor` [man page](https://asciidoctor.org/man/asciidoctor) provides a complete reference of the command line interface.

Refer to the following resources to learn more about how to use the `asciidoctor` command.

- [Process AsciiDoc using the CLI](https://docs.asciidoctor.org/asciidoctor/latest/cli/)
    
- [CLI options](https://docs.asciidoctor.org/asciidoctor/latest/cli/options/)
    

### [](https://asciidoctor.org/#ruby-api)Ruby API

Asciidoctor also provides an API. The API is intended for integration with other Ruby software, such as Rails, GitHub, and GitLab, as well as other languages, such as Java (via AsciidoctorJ) and JavaScript (via Asciidoctor.js).

To use Asciidoctor in your application, you first need to require the gem:

```
require 'asciidoctor'
```

You can then convert an AsciiDoc source file to an HTML file using:

```
Asciidoctor.convert_file 'README.adoc', to_file: true, safe: :safe
```

|   |   |
|---|---|
||When using Asciidoctor via the API, the default safe mode is `:secure`. In secure mode, several core features are disabled, including the `include` directive. If you want to enable these features, you’ll need to explicitly set the safe mode to `:server` (recommended) or `:safe`.|

You can also convert an AsciiDoc string to embeddable HTML (for inserting in an HTML page) using:

```
content = '_Zen_ in the art of writing https://asciidoctor.org[AsciiDoc].'
Asciidoctor.convert content, safe: :safe
```

If you want the full HTML document, enable the `header_footer` option as follows:

```
content = '_Zen_ in the art of writing https://asciidoctor.org[AsciiDoc].'
html = Asciidoctor.convert content, header_footer: true, safe: :safe
```

If you need access to the parsed document, you can split the conversion into discrete steps:

```
content = '_Zen_ in the art of writing https://asciidoctor.org[AsciiDoc].'
document = Asciidoctor.load content, header_footer: true, safe: :safe
puts document.doctitle
html = document.convert
```

Keep in mind that if you don’t like the output Asciidoctor produces, _you can change it!_ Asciidoctor supports custom converters that can handle converting from the parsed document to the generated output.

One easy way to customize the output piecemeal is by using the template converter. The template converter allows you to supply a [Tilt](https://github.com/rtomayko/tilt)-supported template file to handle converting any node in the document.

However you go about it, you _can_ have 100% control over the output. For more information about how to use the API or to customize the output, see:

- [Process AsciiDoc using the API](https://docs.asciidoctor.org/asciidoctor/latest/api/)
    
- [API options](https://docs.asciidoctor.org/asciidoctor/latest/api/options/)
    
- [Safe modes](https://docs.asciidoctor.org/asciidoctor/latest/safe-modes/)