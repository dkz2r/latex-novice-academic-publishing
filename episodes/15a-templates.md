---
title: 'Graphics with TikZ'
teaching: 10
exercises: 3
---

:::::::::::::::::::::::::::::::::::::: questions

- How to generate user-defined graphics in LaTeX?
- What are the advantages and disadvantages of graphic package `TikZ`?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Understand the logic behind `TikZ`
- Learn how to generate user-defined graphs such as flowcharts in LaTeX

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

`TikZ` is a graphics package for LaTeX that allows users to create custom graphics. However, `TikZ` is not a traditional drawing program. Instead, `TikZ` uses code to generate graphics.

To use `TikZ`, load the corresponding package. To do this, insert `\usepackage{tikz}` into the preamble of the document.

## Key Concepts

To generate a TikZ graphic in your document, you must initially open a `tikzpicture` environment:

```latex
\begin{tikzpicture}
\end{tikzpicture}
```

TikZ objects are created on an invisible coordinate system. Each command follows the following pattern:

```latex
\Objectstructure[properties] Coordinates and object specification;
```

The object structure specifies what should be displayed in the graphic. 

- `\draw`: just the borders of an object 
- `\fill`: just the filling of an object
- `\filldraw`: both the borders and the filling of an object
- `\node`: displaying a text or a label



The properties in square brackets specify color, line thickness, style, etc. 

::: callout

There are eight predefined colors in `TikZ`: 

![](fig/15a-graphics-with-tikz/convert_to_jpeg.jpg){alt='Test'}

You can also use more transparent shades of these predefined colors. For example, `green!40` means that the color should be 40% lighter than “pure” green.

In addition, any two standard colors can be mixed. To do this, first specify the first color, then the percentage of the first color, and finally the second color. For example, `red!60!blue` would specify that the mixture consists of 60% red and the remaining 40% blue.

Moreover, colors can also be completely customized. See XXX for more information.

![](fig/15a-graphics-with-tikz/thinkness_overview.pdf){alt='Test1'}





:::

::: callout

There are six predefined lines in `TikZ`:

[Platzhalter für Bild zu Liniendicken]
:::
