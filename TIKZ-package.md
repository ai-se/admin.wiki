# Introduction
Tikz is a Latex package to draw charts. This tutorial is using the following packages.  
You should include them at the beginning.
```tex
\usepackage{graphicx}
\usepackage{subfig}
\usepackage{amsmath}
\usepackage{tikz}
\usepackage{pgfplots}
\usepackage{pgf-pie} % download from https://ctan.org/pkg/pgf-pie?lang=en
```

More examples [here!](http://pgfplots.sourceforge.net/gallery.html)

# Plot scatter
Data should be express as `csv` format  
and them hard code the csv into latex **before** `\begin{document}`.
```tex
\begin{filecontents*}{detla_pd.csv}
X,Y1,Y2,Y3
1,0,0,0
2,0,0,0
3,0,0,0
4,4.7,0,11.1
5,4.7,0.1,11.9
6,5.5,11.1,14.2
7,5.5,11.1,14.2
8,5.6,14.2,16.6
9,5.6,16.6,16.6
10,9.5,16.6,16.6
11,9.5,16.6,16.7
12,9.5,16.6,19
13,11.9,16.6,19.1
14,14.2,16.7,21.4
15,14.3,19,21.4
16,14.3,19.1,22.2
17,14.7,21.4,22.2
18,16.7,22.2,26.2
19,16.7,23.8,28.5
20,16.7,27.7,33.3
21,16.7,28.5,33.4
22,16.7,33,33.6
23,16.7,33.4,36.5
24,21.4,33.6,38.1
25,22.2,33.9,38.9
26,22.6,42.8,42.8
27,23.8,42.8,42.8
28,25.2,42.8,42.8
29,27.7,42.8,42.8
30,28.5,50,50
\end{filecontents*}
```
_To reduce the complexity of main.tex, you can put the `filecontents*` block in separate file and use `\input{xxx.tex}` before `\begin{document}`_

To draw a scatter, do the following
```tex
\begin{figure}[!]
\begin{tikzpicture}
\begin{axis}[
	height=9cm,
	width=8cm,
	grid=major,
	minor tick num=5,
	title={Demonstration of tikz \LaTeX scatter},
	xlabel={$x$-axis},
    ylabel={$y$-axis},
    legend style={at={(0.35,0.95)},anchor=north} % change legend location and style here
    ]
    \addplot table [x=X, y=Y1, col sep=comma, mark=none]  {detla_pd.csv};\addlegendentry{Y1}
    \addplot table [x=X, y=Y2, col sep=comma,mark=*] {detla_pd.csv};\addlegendentry{Y2}
    %\legend{} % add this if you don't need the legend
\end{axis}
\end{tikzpicture} 
\caption{demo 1}
\end{figure}
```
Output

![demo1](https://user-images.githubusercontent.com/3222148/54479906-86c48b80-47f8-11e9-980b-385457e6db28.png)

**Another example**
```tex
\begin{tikzpicture}
\begin{axis}[title=Default arguments]
\addplot+[scatter,scatter src=y]
	{2*x+3};
\end{axis}
\end{tikzpicture}
```
Output

![demo2](https://user-images.githubusercontent.com/3222148/54479938-136f4980-47f9-11e9-9199-b48c1024deac.png)

# Plot histogram
Create data first.   
**Again, `filecontents*` block must locate or inputed BEFORE `\begin{document}`**
```tex
\begin{filecontents}{data.csv}
dist
1
2
2.5
2
1
3.5
3
1
3
2
1
1
0.5
1
1.5
1
\end{filecontents}
```

In the text
```tex
\begin{tikzpicture}
\begin{axis}[
    ybar,
    ymin=0
]
\addplot +[
    hist={
        bins=7,
        data min=0.5,
        data max=4
    }   
] table [y index=0] {data.csv};
\end{axis}
\end{tikzpicture}
```
![hist](https://user-images.githubusercontent.com/3222148/54480014-0c950680-47fa-11e9-82fb-4192edc2a679.png)


# Pie chart
```tex
% require the pgf-pie package
% Download that at https://ctan.org/pkg/pgf-pie?lang=en
\begin{tikzpicture}
\pie [rotate = 180]
    {62/Class A,
     32/Class B, 6/Others}
\end{tikzpicture}
```
Output  
![pie](https://user-images.githubusercontent.com/3222148/54480138-4b778c00-47fb-11e9-9ebb-62b4e57c6d70.png)

_More for pie chart at http://latex-cookbook.net/articles/pie-chart/_
