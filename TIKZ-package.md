_Created by Jianfeng Chen. Contact jchen37@ncsu.edu_

# Introduction
Tikz is a Latex package to draw charts. This tutorial is using the following packages.  
You should include them at the beginning.
```tex
\usepackage{graphicx}
\usepackage{subfig}
\usepackage{amsmath}
\usepackage{tikz}
\usepackage{pgfplots}
\usetikzlibrary{shapes,arrows}
\usepgfplotslibrary{statistics}  % for the boxplot stats
\usepackage{pgf-pie} % for pie chart. download from https://ctan.org/pkg/pgf-pie?lang=en  unzip and put pgf-pie.sty into project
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


# Boxplot

```tex
\begin{tikzpicture}
\begin{axis}[
  boxplot/draw direction=y,
  ylabel={time (s)},
  height=8cm,
  boxplot={
      %
      % Idea: 
      %  place the 
      %  group 1 at 0,2 + 0,4 + 0,6 + 0,8
      %  group 2 at 1,2 + 1,4 + 1,6 + 1,8
      %  group 3 at 2,2 + 2,4 + 2,6 + 2,8
      %  group 3 at 3,2 + 3,4 + 3,6 + 3,8
      %  
      % in a formular:
      draw position={1/5 + floor(\plotnumofactualtype/4) + 1/5*mod(\plotnumofactualtype,4)},
      %
      % that means the box extend must be at most 0.2 :
      box extend=0.15,
  },
  % ... it also means that 1 unit in x controls the width:
  x=3cm,
  % ... and it means that we should describe intervals:
  xtick={0,1,2,...,50},
  x tick label as interval,
  xticklabels={%
      {Data set 1},%
      {Data set 2},%
  },
  x tick label style={
      text width=2.5cm,
      align=center
  },
  cycle list={{red},{blue},{green},{purple}},
]

\addplot
table[row sep=\\,y index=0] {
data\\
60\\
516\\
710\\
503\\
1253\\
};
\addplot
table[row sep=\\,y index=0] {
data\\
759\\
419\\
309\\
883\\
299\\
};
\addplot
table[row sep=\\,y index=0] {
data\\
516\\
480\\
1356\\
200\\
736\\
};
\addplot
table[row sep=\\,y index=0] {
data\\
684\\
340\\
700\\
325\\
377\\
};



\addplot
table[row sep=\\,y index=0] {
data\\
60\\
516\\
710\\
503\\
1253\\
};
\addplot
table[row sep=\\,y index=0] {
data\\
759\\
419\\
309\\
883\\
299\\
};
\addplot
table[row sep=\\,y index=0] {
data\\
516\\
480\\
1356\\
200\\
736\\
};
\addplot
table[row sep=\\,y index=0] {
data\\
684\\
340\\
700\\
325\\
377\\
};
\end{axis}
\end{tikzpicture}
```
Output

![boxplot](https://user-images.githubusercontent.com/3222148/54480397-5ed82680-47fe-11e9-9c05-a5d5d029547a.png)

_As you can see, in the above example, the data is embedded in the text. Obviously, we can put that in separate file._

# Block diagram
```tex
\pgfdeclarelayer{background}
\pgfdeclarelayer{foreground}
\pgfsetlayers{background,main,foreground}
\tikzstyle{sensor}=[draw, fill=blue!20, text width=5em,  text centered, minimum height=2.5em]
\tikzstyle{ann} = [above, text width=5em]
\tikzstyle{naveqs} = [sensor, text width=6em, fill=red!20, minimum height=12em, rounded corners]
\def\blockdist{2.3}
\def\edgedist{2.5}
\begin{tikzpicture}
    \node (naveq) [naveqs] {Navigation equations};
    \path (naveq.140)+(-\blockdist,0) node (gyros) [sensor] {Gyros};
    \path (naveq.-150)+(-\blockdist,0) node (accel) [sensor] {Accelero-meters};
    
    \path [draw, ->] (gyros) -- node [above] {$\alpha$}  (naveq.west |- gyros) ;
    \path [draw, ->] (accel) -- node [above] {$\beta$}  (naveq.west |- accel);
    \node (IMU) [below of=accel] {IMU};
    \path (naveq.south west)+(-0.6,-0.4) node (INS) {INS};    

    \begin{pgfonlayer}{background}
        \path (gyros.west |- naveq.north)+(-0.5,0.3) node (a) {};
        \path (INS.south -| naveq.east)+(+0.3,-0.2) node (b) {};
        \path[fill=yellow!20,rounded corners, draw=black!50, dashed]
            (a) rectangle (b);
        \path (gyros.north west)+(-0.2,0.2) node (a) {};
        \path (IMU.south -| gyros.east)+(+0.2,-0.2) node (b) {};
        \path[fill=blue!10,rounded corners, draw=black!50, dashed]
            (a) rectangle (b);
    \end{pgfonlayer}
\end{tikzpicture}
```
Output

![block](https://user-images.githubusercontent.com/3222148/54480567-5bde3580-4800-11e9-8b5a-80418f34a69b.png)
