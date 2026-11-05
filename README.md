# Steve's (updated) Jujutsu Tutorial

[Read the updated version here](https://lookbusy1344.github.io/jujutsu-tutorial/), or
[download it as a PDF](https://lookbusy1344.github.io/jujutsu-tutorial/jujutsu-tutorial.pdf).

This is an expanded version of Steve Klabnik's original tutorial, with extra
chapters and fixes. Thanks to Steve for his work — you can find it at
[steveklabnik/jujutsu-tutorial](https://github.com/steveklabnik/jujutsu-tutorial)

Claude and Codex helped complete this edition. Every command in the book has
been checked against the jj command line.

## Requirements

Building the book requires [mdBook]. To get it:

[mdBook]: https://github.com/rust-lang/mdBook

```bash
$ cargo install mdbook
```

Or you can also install via Homebrew:

```bash
$ brew install mdbook
```

## Building

To build the book, type:

```bash
$ mdbook build
```

The HTML output will be in the `book/html` subdirectory. To check it out, open
it in your web browser. If [mdbook-pdf] is installed, the build also writes
`book/pdf/output.pdf`.

[mdbook-pdf]: https://github.com/HollowMan6/mdbook-pdf

_Firefox:_
```bash
$ firefox book/html/index.html                       # Linux
$ open -a "Firefox" book/html/index.html             # OS X
$ Start-Process "firefox.exe" .\book\html\index.html # Windows (PowerShell)
$ start firefox.exe .\book\html\index.html           # Windows (Cmd)
```

_Chrome:_
```bash
$ google-chrome book/html/index.html                # Linux
$ open -a "Google Chrome" book/html/index.html      # OS X
$ Start-Process "chrome.exe" .\book\html\index.html # Windows (PowerShell)
$ start chrome.exe .\book\html\index.html           # Windows (Cmd)
```