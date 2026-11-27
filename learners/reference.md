---
title: 'Reference'
---

## Glossary


### [Citations and References](episodes/12-citations-and-references.md)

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


### [Context Sensitive Quotations](episodes/13-context-sensitive-quotations.md)

- New content coming up soon!

### [Structuring Sources](episodes/14-structuring-sources.md)

- Use `\input{<filename>}` or `\include{<filename>}` to insert content from external `.tex` files into your main document. `input` includes your content directly, while `include` start a new page before inserting the content.
- Use  `\includeonly{<filename>}` in the preamble  to restrict which files are compiled.  
- The following commands help organize the structure of a document and automatically adjust formatting such as page numbering: `\frontmatter`, `\mainmatter`, `\backmatter`, and `\appendix`.

### [Loading and Manipulating Data](episodes/15-loading-and-manipulation-data.md)

- New content coming up soon!

