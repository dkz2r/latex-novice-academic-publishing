---
title: 'Reference'
---

## Glossary


### [Citations and References](episodes/01-citations-and-references.md)

- Use the `biblatex` package for citation and reference management: `\usepackage[<option>]{biblatex}`.
  - Common options include the citation style and sorting method, e.g.: `\usepackage[style=authoryear, sorting=nyt, backend=biber]{biblatex}`
- `biblatex` requires a bibliography backend to process and sort entries. The recommended backend is `Biber`. You may need to configure your LaTeX editor.
- References are usually stored in a BibTeX file (`.bib`). Each entry follows this format: `@<type>{<cite_key>, <key> = {<value>}, ...}`
  - Common entry types: `article`, `book`, `online`, `misc`, `manual`, `proceedings`, ...
  - Common fields: `author`, `title`, `journal`, `date`, `pages`, `publisher`, ...
- Link your `.bib` file in the preamble with `\addbibresource{<file_name>.bib}`.
- Citing a reference with `\cite{<cite_key>}`
  - Granular citation commands allow you to reference specific parts of a citation: `\citeauthor{<cite_key>}`, `citetitle{<cite_key>}` and `\citeyear{<cite_key>}` we can control apparence in the document
- Smart citation commands automatically adapt the citation style: `\autocite{}` and `\smartcite{}`.


### [Context Sensitive Quotations](episodes/02-context-sensitive-quotation.md)

- New content coming up soon!

### [Loading and Manipulating Data](episodes/03-loading-and-manipulating-data.md)

- New content coming up soon!

### [Graphics with TikZ](episodes/04-tikz.md)

- New content coming up soon!

### [Journal Templates](episodes/05-journal.md)

- New content coming up soon!


