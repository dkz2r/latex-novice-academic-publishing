---
title: 'Graphics with TikZ'
teaching: 10
exercises: 3
---

:::::::::::::::::::::::::::::::::::::: questions

- How to generate user-defined graphics in LaTeX?
- What are the advantages and disadvantages of the graphic package `TikZ`?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Understand the logic behind `TikZ`
- Learn how to generate user-defined graphs such as flowcharts in LaTeX

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

`TikZ` is a graphics package for LaTeX that allows users to create custom graphics. However, `TikZ` is not a traditional drawing program. Instead, `TikZ` uses code to generate graphics.

To use `TikZ`, load the corresponding package. To do this, insert `\usepackage{tikz}` into the preamble of the document.

## Key Concepts

To generate a `TikZ` graphic in your document, you must initially open a `tikzpicture` environment:

```latex
\begin{tikzpicture}
\end{tikzpicture}
```

TikZ objects are created on an invisible coordinate system. Each command follows the following pattern:

```latex
\Objectstructure[properties] coordinates and object specification;
```

The object structure specifies what should be displayed in the graphic: 

| Command | Generated Object Structure | 
|---------|----------------------------|
|`\draw`| display only the borders of an object|
|`\fill`| display only the filling of an object|
|`\filldraw`| display both the borders and the filling of an object |

The properties in square brackets specify color, line thickness, style, etc. 

There are eight predefined colors in `TikZ`: 

![](fig/15a-graphics-with-tikz/color_overview_larger.svg){alt='Color availability in TikZ'}

You can also use more transparent shades of these predefined colors. For example, `green!40` means that the color should be 40% lighter than “pure” green. In addition, any two standard colors can be mixed. To do this, first specify the first color, then the percentage of the first color, and finally the second color. For example, `red!60!blue` would specify that the mixture consists of 60% red and the remaining 40% blue. Moreover, colors can also be completely customized. See XXXX for more information.

Just as `TikZ` provides predefined colors, it also offers predefined thicknesses for objects such as lines or curves: 

![](fig/15a-graphics-with-tikz/thinkness_overview_larger.svg){alt="Thinkness availabilty"}

Finally, objects can be defined using coordinates and specifications. Below is an overview of frequently used objects and how to specify them: 


| Object | Syntax/Command | Explanation |
|--|--------|-------|
| Line | `\draw (x1,y1) -- (x2,y2);` | The points (x1, y1) and (x2, y2) in the invisible coordinate system are connected by a line represented by `--`. |
| Curve | `	\draw (x1,y1) .. controls (cx,cy) .. (x2,y2);` | The points (x1, y1) and (x2, y2) in the invisible coordinate system get linked. The curve or line connecting the points must pass through all specified control points. In the sample code, the curve must therefore pass through control point (cx, cy).  |
| Arrow | `	\draw[->] (x1,y1) -- (x2,y2);` | The points (x1, y1) and (x2, y2) are connected by an arrow pointing to the right. As can be seen from the code, only one property of a line is specified for this straight arrow.  |
| Dot | `	\filldraw (x,y) circle (radius);` | Create a point at (x, y) with the specified radius. |
| Rectangle | `\draw (x1,y1) rectangle (x2,y2);` | Specify the two opposite points (x1, y1) and (x2, y2) between which a rectangle is drawn.  |
| Ellipse | `\draw (x,y) ellipse (a and b);` | An ellipse is created at the point (x, y) with a horizontal radius of a and a vertical radius of b.  |
| Triangle | `\draw (x1,y1) -- (x2,y2) -- (x3,y3) -- cycle;` | Three points are connected by lines. \\ The `-- cycle` option specifies that the lines should loop back to the starting point. `-- cycle` can also be used to close other objects, such as polygons, which can be created using a similar pattern to triangles but are not listed in this table. |
| Circle | `\draw (x,y) circle (radius);` | A circle with a specified radius is created at point (x, y). |

::: caution

It is important to place a semicolon `;` at the end of each `TikZ` command. This tells `TikZ` that the command is complete. You can then move on to the next command, or, if this was the last command, the figure will be rendered. Omitting the semicolon will cause a LaTeX error.

:::

Now that the basic structure of `TikZ` has been outlined, the following simple example demonstrates how to apply it. The goal is to generate the following graphic using `TikZ`. 

![](fig/15a-graphics-with-tikz/simple_instruction.svg){alt="Simple instruction"}

```latex
\begin{tikzpicture}
    \draw (0,0) -- (2,2);
	  \draw (2,0) -- (0,2);
	  \filldraw[red!50](1,1) circle (2pt);
\end{tikzpicture}
```

We draw two lines with standard color and standard thickness in our invisible coordinate system. Exactly at the intersection of the two lines, which we must determine ourselves based on the lines’ specifications, we mark a point that has 50% of the color intensity of the predefined shade of red. 

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 1: A Simple Graphic using TikZ

The goal is to generate the following graphic using `TikZ`. 

![](fig/15a-graphics-with-tikz/house_plot.svg){alt="Challenge 1"}


:::::::::::::::::::::::: solution

```latex
\begin{tikzpicture}

 % Drawing a blue square for the front of the house
\filldraw[draw=black, fill=blue!50, thick] (0,0) rectangle (4,3);

% Draw a red triangle on top of it to depict the roof
\filldraw[draw=black, fill=red!60!black, thick] (0,3) -- (2,5) -- (4,3) -- cycle;

% Draw a square for the door
\filldraw[draw=black, fill=brown!50!white] (0.5,0) rectangle (1.5,1.8);

% Draw a dot for the doorknob
\filldraw[black] (1.3,0.9) circle (0.08);

% Draw a yellow square for the window
\filldraw[draw=black, fill=yellow!30] (2.8,1.5) rectangle (3.7,2.5);

% Draw a vertical line and a horizontal line for the crossbars of the window
\draw[black, thick] (3.25,1.5) -- (3.25,2.5); 
\draw[black, thick] (2.8,2.0) -- (3.7,2.0);   

\end{tikzpicture}
```

:::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::

## Add Labels to Graphics

Graphics in `TikZ` can be expanded with labels and captions. 
In order to do this, use the `\node` command when defining a label individually as a separate argument, and use the `node` argument within the object specification of a graphical object when that label is specified directly along with a graphical object. 

Similar to graphical objects, the point in the invisible coordinate system must also be specified for labels and text. By default, the label is then positioned exactly at this point in the coordinate system. In addition, you can use the arguments `above`, `below`, `left`, `right`, `above right`, `below left`, etc., to specify if the label should be located in the immediate surroundings of a specified point in the coordinate system, but not directly at this point. 

In addition, there are other advanced options for specifying label positions, such as `anchor=center`, which centers the text; `rotate=45`, which rotates the label by 45%; or `sloped`, which causes a label to follow a line. For an overview of these advanced specifications, see XXXXX. 

The following are two examples of how labels can be created using a separate call or as an argument within another call: 




