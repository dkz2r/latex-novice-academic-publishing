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

`TikZ` is a graphics package for LaTeX that enables users to create custom graphics. However, it is not a traditional drawing program. Instead, it uses code to generate graphics.

In order to use `TikZ`, the corresponding package must be loaded. This can be done by inserting the command `\usepackage{tikz}` into the preamble of your document.

After that, open a `tikzpicture` environment to generate a `TikZ` graphic in your document.

```latex
\begin{tikzpicture}
\end{tikzpicture}
```

`TikZ` objects are created on an invisible coordinate system. In this system, one point corresponds to one centimeter in the default settings. 

Each command follows the following pattern:

```latex
\Objectstructure[properties] coordinates and object specification;
```
::: caution

It is important to end each `TikZ` command with a semicolon. This tells `TikZ` that the command is finished. Then, you can move on to the next command. If this is the last command, the figure will be rendered. Omitting the semicolon will cause a LaTeX error.

:::

The object structure specifies what should be displayed in the graphic:

| Command | Generated Object Structure | 
|---------|----------------------------|
|`\draw`| Only display the borders of an object.|
|`\fill`| Only display the filling of an object.|
|`\filldraw`| Display both the borders and the filling of an object.|

The properties in square brackets specify aspects like color, line thickness, and style. The next section introduces some predefined options in `TikZ`. his section, however, should only briefly introduce the main concept behind graphics in `TikZ`.

As previously mentioned, objects can be defined using coordinates and specifications. The following is an overview of frequently used objects and how to specify them.  

| Object | Syntax/Command | Explanation |
|--|--------|-------|
| Line | `\draw (x1,y1) -- (x2,y2);` | The points `(x1, y1)` and `(x2, y2)` in the invisible coordinate system get connected by a line represented by `--`.|
| Curve | `	\draw (x1,y1) .. controls (cx,cy) .. (x2,y2);` | The points `(x1, y1)` and `(x2, y2)` in the invisible coordinate system get linked. The curve or line connecting the points must pass through all specified control points. In the example code, the curve must therefore pass through control point `(cx, cy)`.|
| Arrow | `	\draw[->] (x1,y1) -- (x2,y2);` | The points `(x1, y1)` and `(x2, y2)` get connected by an arrow pointing to the right. It can be seen from the code that only one line is specified for this straight arrow.|
| Dot | `	\filldraw (x,y) circle (radius);` | Create a point at `(x, y)` with the specified radius. |
| Ellipse | `\draw (x,y) ellipse (a and b);` | An ellipse is created at the point `(x, y)` with a horizontal radius of a and a vertical radius of `b`.|
| Triangle | `\draw (x1,y1) -- (x2,y2) -- (x3,y3) -- cycle;` | Three points get connected by lines. \\ The `-- cycle` option specifies that the lines should loop back to the starting point. `-- cycle` can also be used to close other objects, such as polygons, which can be created using a similar pattern to triangles but are not listed in this table.|
| Circle | `\draw (x,y) circle (radius);` | A circle with a specified radius is created at point `(x, y)`. |

Once the basic structure of `TikZ` has been outlined, the following simple example will illustrate how to create a graphic:

![](fig/15a-graphics-with-tikz/introductory_example.svg){alt="Introductory Example" width="50%" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px;"}

```latex
\begin{tikzpicture}
	\draw (0,0) -- (2,2);
	\draw (2,0) -- (0,2);
	\filldraw (1,1) circle (2pt);
\end{tikzpicture}
```

As you can see in the graphic above, we draw two lines in the invisible coordinate system: one from `(0,0)` to `(2,2)`, and the other from `(2,0)` to `(0,2)`. We mark a point at the intersection of these two lines, which appears as the point `(1,1)`  

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 1: Find the Error and Correct It

What's wrong here? Correct the code to generate the following graph.

```latex
\begin{tikzpicture}
  \draw (0,0) -- (5,0)
  \draw (0,0) .. controls (2.5,4) .. (5,0)
  \draw (2.5, 5) circle (2cm)
  \draw (2.5, 0) -- (2.5,7)
\end{tikzpicture}
```
![](fig/15a-graphics-with-tikz/correct_the_error.svg){alt="Challenge 1: Correct the Error" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px;"}

:::::::::::::::::::::::: solution

The code above is missing semicolons at the end of each argument. This causes LaTeX to generate an error. The corrected version of the code follows: 

```latex
\begin{tikzpicture}
  \draw (0,0) -- (5,0);
  \draw (0,0) .. controls (2.5,4) .. (5,0);
  \draw (2.5, 5) circle (2cm);
  \draw (2.5, 0) -- (2.5,7);
\end{tikzpicture}
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## Predefined Colors and Thicknesses

`TikZ` provides predefined properties for colors and line widths, as already mentioned in the previous section.

![](fig/15a-graphics-with-tikz/available_colors_tikz.svg){alt='Colors available in TikZ.'}

`TikZ` also provides the option to use more transparent shades of predefined colors. For example, `green!40` means the color should be 40% lighter than "pure" green. Additionally, you can mix any two standard colors. To do so, first specify the first color, then the percentage of that color, and finally the second color. For instance, `red!60!blue` would indicate a mixture consisting of 60% red and 40% blue. 

::: callout

In addition to the predefined colors in `TikZ`, you can also define customized colors using RGB and HEX. When you load the `TikZ` package, the `xcolor` package is automatically loaded as well. With the `xcolor` package, you can use the command `\definecolor()` to create your own colors using RGB or HEX. Defining these in the preamble allows you to use the colors throughout the entire document. However, if you define them within a `tikzpicture` environment, they only apply locally.

```latex
\begin{tikzpicture} 
	% This example RGB definition produces a dark green color
	\definecolor{myRGBgreen}{RGB}{45, 80, 6} 
	
	% This example HEX definition produces a light yellow color
	\definecolor{myHEXyellow}{HTML}{FFF5B0}
	
	% Draw two dots using the costumized colors
	\filldraw[myRGBgreen] (0,0) circle(0.25cm);
	\filldraw[myHEXyellow] (1,0) circle(0.25cm);
\end{tikzpicture}
```

![](fig/15a-graphics-with-tikz/rgb_hex_colored_dots.svg){alt='Using Costumized Colors in TikZ.' width="50%" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px;"}

:::


Just as `TikZ` provides predefined colors, it also offers predefined thicknesses for objects such as lines or curves: 

![](fig/15a-graphics-with-tikz/thinkness_overview_larger.svg){alt="Thinkness availabilty"}

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 2: A Colorful Graphic in TikZ

Create the following colorful picture. 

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

In addition, there are other advanced options for specifying label positions, such as `anchor=center`, which centers the text; `rotate=45`, which rotates the label by 45°; or `sloped`, which causes the label to follow a line. However, these advanced labeling options are never discussed in greater detail here. 

The following illustrates that, regardless of whether you define the text as a separate command and position it above an object in the invisible coordinate system, or simply specify the text as an argument within the command for another object, the resulting graphic will look identical. Neither of these two methods is “the right one.” Rather, they are two possible options, and depending on the graphic to be generated, the method best suited for inserting text elements should be used. 

![](fig/15a-graphics-with-tikz/illustration_syntaxes_test_elements.svg){alt="Inserting text elements"}

```latex
\begin{tikzpicture}
	\filldraw[magenta] (0,0) circle(0.25cm);
	\node at (0,1){This is a magenta-colored dot};
\end{tikzpicture}
```

```latex
\begin{tikzpicture}
	\filldraw[magenta] (0,0) circle(0.25cm) node[above=1cm, anchor=center, black]{This is a magenta colored-dot};
\end{tikzpicture}
```
## Defining Reusable Styles

If certain characteristics of objects are to be used frequently, there is no need to define them individually each time. Instead, frequently used characteristics can be  defined in so-called “styles,” which can subsequently be accessed directly by their respective names.

Styles for TikZ can be defined globally or locally in LaTeX. With a global definition, the styles are available throughout the entire document. Global definitions are specified using `\tikzset{}` outside a TikZ picture environment. 

```latex
\tikzset{
    stylename/.style={property1, property2,...}
}
```

Local definitions, on the other hand, are defined within a TikZ picture environment and are only available within that environment. 

```latex
\begin{tikzpicture}[
    stylename/.style={property1, property2, ...}
]
```
The creation and use of styles will now be demonstrated using the example of generating a flowchart. The styles used for the flowchart in this example are defined locally. However, the same styles could alternatively be defined globally. 

In the code, you can see that called styles can also be given a name. Although this isn't necessary, this can be helpful if the objects are to be connected later by lines or arrows, since you can then specify that the line should snap to a specific edge of the object.  `\draw[->] (q1.south) -- (yes.north);` means that an arrow should be drawn from the southern center of object `q1` to the northern center of object `yes`. 

![](fig/15a-graphics-with-tikz/umbrella_example.svg){alt="Flowchart"}

```latex
\begin{tikzpicture}[
	questionnode/.style={rectangle, draw=black, very thick, fill=yellow!20, minimum width=3cm, minimum height=1cm},
	answernode/.style={rectangle, draw=black, very thick, fill=cyan!20, minimum width=2cm, minimum height=1cm}]
	
	\node[questionnode] (q1) at (0,4) {Is it raining?};

	\node[answernode] (no) at (-2,2) {No!};
	\node[answernode] (yes) at (2,2) {Yes!};
	

	\node[questionnode] (q2) at (2,0) {It would be a good idea to bring an umbrella.};

	\draw[->] (q1.south) -- (yes.north);
	\draw[->] (q1.south) -- (no.north) ;
	\draw[->] (yes.south) -- (q2.north);
	
\end{tikzpicture}

```

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 3: Reproduce a simple Flowchart

Try to reproduce the following flowchart in `TikZ`. 

![](fig/15a-graphics-with-tikz/grabacoffee.svg){alt="Challenge3_Flowchart"}

:::::::::::::::::::::::: solution

```latex
\begin{tikzpicture}[
	curl/.style={circle, minimum size=1cm,
		fill=red!5, draw=red, very thick}]
	
	\node[curl] (c1) at (0,3) {Tired?};
	\node[curl] (c2) at (0,0) {Grab a coffee!};
	
	\draw[->] (c1.south) -- (c2.north);
	
\end{tikzpicture}
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::





