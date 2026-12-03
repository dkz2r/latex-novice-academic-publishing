---
title: Setup
---

## Software Setup

This workshop will be demonstrated using [TeXStudio](https://www.texstudio.org/) to write and
render LaTeX documents. TeXStudio is a feature-rich, integrated LaTeX writing environment with
syntax highlighting, an integrated PDF viewer, and inline error checking. It is available for
Windows, macOS, and Linux.

Because TeXStudio is an *editor*, it needs a separate LaTeX *distribution* to compile documents.
The distribution provides the compilers and various packages which we will use throughout this
workshop. We recommend the [TeX Live](https://www.tug.org/texlive/) distribution.

Our [An Introduction to LaTeX Typesetting][latex-intro] course describes in detail the installation process.

::: caution

The distribution is quite large and can take quite a while to install! Please make sure to do this
ahead of the workshop!

:::

::: callout

It is not a requirement that you use TeXStudio - if you have an alternative IDE you would prefer,
that is perfectly fine!

:::


## Verify Installation

Open TeXStudio. 

Create a new file by selecting "File" > "New" (or pressing `Ctrl+N`) and paste the following
code into the editor. This document loads all of the packages used throughout the workshop, so
compiling it successfully confirms that your installation is complete.

```latex
\documentclass{article}
\usepackage{amsmath}                     % mathematics formatting
\usepackage{array}                       % extended table column types
\usepackage[ngerman,english]{babel}      % multilingual support
\usepackage[style=authoryear]{biblatex}  % bibliography management
\usepackage{booktabs}                    % professional table rules
\usepackage[autostyle]{csquotes}         % context-sensitive quotation
\usepackage{enumitem}                    % customisable lists
\usepackage[margin=1in]{geometry}        % page layout
\usepackage{graphicx}                    % including graphics
\usepackage{hyperref}                    % hyperlinks and cross-references
\usepackage{lipsum}                      % placeholder text
\usepackage{multirow}                    % multi-row table cells
\usepackage[parfill]{parskip}            % paragraph spacing
\usepackage{siunitx}                     % scientific units
\usepackage{tgtermes}                    % TeX Gyre Termes font
\usepackage{wrapfig}                     % text-wrapped figures
\usepackage[table]{xcolor}               % colour support
\usepackage{tikzpicture}                 % graphic
\begin{document}
Hello, \LaTeX!
\end{document}
```

## Backup Option: Overleaf

If you are unable to install software on your device (for example, because it is a
managed or corporate machine), you can use **Overleaf** as a browser-based alternative.
Overleaf is a free, online LaTeX editor — no installation is required, and it works in any
modern web browser.

::::::::::::::::::::::::::::::::::::::::: callout

### Using Overleaf Instead of a Local Installation

Please note that local installation of TeXStudio is strongly preferred for this workshop, as some
exercises may rely on features or file access that are not available in the browser-based
environment. Use Overleaf only if you cannot install software on your machine.

::::::::::::::::::::::::::::::::::::::::::::::::
