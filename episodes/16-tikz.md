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

The properties in square brackets specify aspects like color, line thickness, and style. The next section introduces some predefined options in `TikZ`. This section, however, should only introduce the main concept behind graphics in `TikZ`.

As previously mentioned, objects can be defined using coordinates and specifications. The following table provides an overview of frequently used objects and how to specify them.  

| Object | Syntax/Command | Explanation |
|--|--------|-------|
| Line | `\draw (x1,y1) -- (x2,y2);` | The points `(x1, y1)` and `(x2, y2)` in the invisible coordinate system get connected by a line represented by `--`.|
| Curve | `	\draw (x1,y1) .. controls (cx,cy) .. (x2,y2);` | The points `(x1, y1)` and `(x2, y2)` in the invisible coordinate system get linked. The curve or line connecting the points must pass through all specified control points. In the example code, the curve must therefore pass through the control point `(cx, cy)`.|
| Arrow | `	\draw[->] (x1,y1) -- (x2,y2);` | The points `(x1, y1)` and `(x2, y2)` get connected by an arrow pointing to the right. It can be seen from the code that only one line is specified for this straight arrow.|
| Dot | `	\filldraw (x,y) circle (radius);` | Create a point at `(x, y)` with the specified radius. |
| Ellipse | `\draw (x,y) ellipse (a and b);` | An ellipse is created at the point `(x, y)` with a horizontal radius of `a` and a vertical radius of `b`.|
| Triangle | `\draw (x1,y1) -- (x2,y2) -- (x3,y3) -- cycle;` | Three points get connected by lines. \\ The `-- cycle` option specifies that the lines should loop back to the starting point. `-- cycle` can also be used to close other objects, such as polygons, which can be created using a similar pattern to triangles.|
| Circle | `\draw (x,y) circle (radius);` | A circle with a specified radius is created at point `(x, y)`. |

Once the basic structure of `TikZ` has been outlined, the following simple example will illustrate how to create a graphic:

![](fig/15a-graphics-with-tikz/introductory_example.svg){alt="Introductory Example" width="40%" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px; filter: none !important;"}

```latex
\begin{tikzpicture}

% Draw a line from point (0,0) to point (2,2)
	\draw (0,0) -- (2,2);
	
% Draw a line from point (2,0) to point (0,2)
	\draw (2,0) -- (0,2);
	
% Draw a point at the intersection at (1,1)
	\filldraw (1,1) circle (2pt);
	
\end{tikzpicture}
```

As you can see in the graphic above, we draw two lines in the invisible coordinate system: one from `(0,0)` to `(2,2)`, and the other from `(2,0)` to `(0,2)`. We mark a point at the intersection of these two lines, which appears as the point `(1,1)`  

::::::::::::::::::::::::::::::::::::: challenge

::::::::::::::::::::::::::::::::::::::::::::::::

## Predefined Colors and Thicknesses

`TikZ` provides predefined properties for colors and line widths, as already mentioned in the previous section.

![](fig/15a-graphics-with-tikz/available_colors_tikz.svg){alt='Colors available in TikZ.' style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px; filter: none !important;"}

`TikZ` also provides the option to use more transparent shades of predefined colors. For example, `green!40` means the color should be 40% lighter than "pure" green. Additionally, you can mix any two standard colors. To do so, first specify the first color, then the percentage of that color, and finally the second color. For instance, `red!60!blue` would indicate a mixture consisting of 60% red and 40% blue. 

::: callout

Along with the predefined colors in `TikZ`, customized colors can be defined using RGB and HEX. Loading the `TikZ` package automatically loads the `xcolor` package as well. Using the `xcolor` package, you can create your own colors with the command `\definecolor()`. Defining colors in the preamble allows you to use them throughout the entire document. However, definitions within a `tikzpicture` environment only apply locally.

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

![](fig/15a-graphics-with-tikz/rgb_hex_colored_dots.svg){alt='Using Costumized Colors in TikZ.' width="50%" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px; filter: none !important;"}

For more information about the `xcolor` package and how to define custom colors, see: [Using colors in LaTeX](https://www.overleaf.com/learn/latex/Using_colors_in_LaTeX).

:::

Similarly to how `TikZ` provides predefined colors, it also offers predefined thicknesses for objects such as lines and curves.

![](fig/15a-graphics-with-tikz/thinkness_overview_larger.svg){alt="Thinkness availabilty"}

::::::::::::::::::::::::::::::::::::: challenge

::::::::::::::::::::::::::::::::::::::::::::::::

## Add Labels to Graphics

`TikZ` graphics can be expanded with text elements. 
There are two ways to do this. First, use the `\node` command when defining a text element as a separate argument. Second, use the `node` argument within the object specification of a graphical object when specifying a text element directly along with a graphical object. 

Similarly to graphical objects, a point in the invisible coordinate system must be specified for a text element. By default, the text element is then positioned at this exact point in the coordinate system. Additionally, you can use arguments such as `above`, `below`, `left`, `right`, `above right`, and `below left` to specify that the text element should be located in the immediate surroundings of a specified point in the coordinate system but not directly at that point. 

More advanced options are also available for specifying the position of text elements. For example, you can use the `anchor=center` option to center the text, the `rotate=45` option to rotate it 45°, or the `sloped` argument to align it with a line. An extended overview of advanced positioning options can be found at: [Drawing, positioning, and aligning nodes](https://tikz.org/examples/chapter-03-drawing-positioning-and-aligning-nodes/).

The following code demonstrates that regardless of whether you define a text element as a separate command positioned above an object in the invisible coordinate system or specify the text as an argument within the command for another object, the resulting graphic will look identical. Neither method is superior. Rather, they are two possible options. Depending on the graphic to be generated, use the method best suited for inserting text elements.  

![](fig/15a-graphics-with-tikz/illustration_syntaxes_test_elements.svg){alt="Inserting text elements" width="40%"  style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px; filter: none !important;"}

```latex
\begin{tikzpicture}

% Specify a magenta-colored dot at (0,0)
	\filldraw[magenta] (0,0) circle(0.25cm);
	
% Specify a text element directly below it
	\node at (0,1){This is a magenta-colored dot};
	
\end{tikzpicture}
```

```latex
\begin{tikzpicture}

% Specify the point and its associated text element together
	\filldraw[magenta] (0,0) circle(0.25cm) node[above=1cm, anchor=center, black]{This is a magenta colored-dot};
	
\end{tikzpicture}
```

## Defining Reusable Styles

If certain object characteristics are to be used frequently within a `TikZ` graphic, there is no need to define them individually each time. Instead, these characteristics can be defined in "styles", which can then be accessed by their defined name.

`TikZ` styles can be defined globally or locally in LaTeX. Global definitions make the styles available throughout the entire document. Global definitions are specified using the command `\tikzset{}` outside of a TikZ picture environment. 

```latex
\tikzset{
    stylename/.style={property1, property2,...}
}
```
Local definitions, on the other hand, are defined within a `TikZ` picture environment and are only available within that specific environment. 

```latex
\begin{tikzpicture}[
    stylename/.style={property1, property2, ...}
]
```
Now, the creation and use of styles will be demonstrated by generating a flowchart. In this example, the styles used for the flowchart are defined locally. However, the flowchart could also be generated using global styles. If multiple flowcharts using the same styles are to be included in one document, defining the styles globally may even be more efficient.

In the code, you will see that objects can be named. This isn't necessary, but it can be helpful if you generate a larger graphic or if the objects are to be connected by lines or arrows, since you can specify that the line should snap to a specific edge of an object.  For example, the code `\draw[->] (q1.south) -- (yes.north);` draws an arrow from the southern center of object `q1`  to the northern center of object `yes`.

![](fig/15a-graphics-with-tikz/umbrella_example.svg){alt="Flowchart" width="40%" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px; filter: none !important;"}

```latex
\begin{tikzpicture}[
% Define a style for question boxes and a style for answer boxes
	questionnode/.style={rectangle, draw=black, very thick, fill=yellow!20, minimum width=3cm, minimum height=1cm},
	answernode/.style={rectangle, draw=black, very thick, fill=cyan!20, minimum width=2cm, minimum height=1cm}]
	
% Use the defined styles for text elements and place them in the coordinate system
% Assign additional names to the graphic objects, such as “q1”
	\node[questionnode] (q1) at (0,4) {Is it raining?};
	\node[answernode] (no) at (-2,2) {No!};
	\node[answernode] (yes) at (2,2) {Yes!};
	\node[questionnode] (q2) at (2,0) {It would be a good idea to bring an umbrella.};

% Define connecting arrows between the objects 
	\draw[->] (q1.south) -- (yes.north);
	\draw[->] (q1.south) -- (no.north) ;
	\draw[->] (yes.south) -- (q2.north);
	
\end{tikzpicture}

```

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 1: Find the Error and Correct It

What's wrong here? Correct the code to generate the following graph.

```latex
\begin{tikzpicture}
  
% Drawing the horizontal baseline
  \draw (0,0) -- (5,0)
  
% Drawing the chime above the baseline
  \draw (0,0) .. controls (2.5,4) .. (5,0)
  
% Drawing the loop
  \draw (2.5, 5) circle (2cm)
  
% Drawing the vertical line
  \draw (2.5, 0) -- (2.5,7)
  
\end{tikzpicture}
```
![](fig/15a-graphics-with-tikz/correct_the_error.svg){alt="Challenge 1: Correct the Error" width="40%"  style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px; filter: none !important;"}

:::::::::::::::::::::::: solution

The code above is missing semicolons at the end of each argument. This causes LaTeX to generate an error. The corrected version of the code follows: 

```latex
\begin{tikzpicture}

% Drawing the horizontal baseline
  \draw (0,0) -- (5,0);
  
% Drawing the chime above the baseline
  \draw (0,0) .. controls (2.5,4) .. (5,0);
  
% Drawing the loop
  \draw (2.5, 5) circle (2cm);
  
% Drawing the vertical line
  \draw (2.5, 0) -- (2.5,7);
  
\end{tikzpicture}
```

:::::::::::::::::::::::::::::::::

## Challenge 2: A Colorful Graphic in TikZ

Now that you've learned how to use colors and line thicknesses with `TikZ`, try to recreate the following colored graphic. Don't try to match every shade and line thickness exactly; instead, focus on capturing the basic idea.

![](fig/15a-graphics-with-tikz/house_plot.svg){alt="Challenge 1" width="40%" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px;  filter: none !important;"}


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

## Challenge 3: Reproduce a simple Flowchart

Try to reproduce the following flowchart in `TikZ`. 

![](fig/15a-graphics-with-tikz/grabacoffee.svg){alt="Challenge3_Flowchart" width="40%" style="background-color:white; padding:0em; border:1px solid #ddd; border-radius:4px; filter: none !important;"}

:::::::::::::::::::::::: solution

```latex
\begin{tikzpicture}[
  
% Define the style for the circles in the flowchart
	curl/.style={circle, minimum size=1cm,
	fill=red!5, draw=red, very thick}]
	
% Use the defined styles for text elements and place them in the coordinate system
	\node[curl] (c1) at (0,3) {Tired?};
	\node[curl] (c2) at (0,0) {Grab a coffee!};
	
% Define a connecting arrow between the objects 
	\draw[->] (c1.south) -- (c2.north);
	
\end{tikzpicture}
```

:::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: keypoints

- `TikZ` allows users to create user-defined graphics using code in LaTeX
- Objects in `TikZ` are arranged on an invisible coordinate system 
- Both predefined and user-defined properties can be applied to objects in `TikZ`
- Graphics can be enhanced with text elements 
- Frequently used properties in `TikZ` can be defined in styles and automatically accessed through their definitions

::::::::::::::::::::::::::::::::::::::::::::::::




