## What
[arXiv](https://arxiv.org/): Started in August 1991, arXiv.org (formerly xxx.lanl.gov) is a highly-automated electronic archive and distribution server for research articles. Covered areas include physics, mathematics, computer science, nonlinear sciences, quantitative biology, quantitative finance, and statistics. arXiv is maintained and operated by the Cornell University Library with guidance from the arXiv Scientific Advisory Board and the arXiv Member Advisory Board, and with the help of numerous subject moderators.

## Why
Upload your paper before being accepted or published in order to share it or cite it.

## How
[Instructions](https://docs.google.com/document/d/1G4tMzH9QwEROFprNafgi4F0iE6GqZQkNzgc5yE7dy14/edit?usp=sharing)


0. Clean latex source files.

Move all unnecessary files into an “old” directory. 

1. No nested structure.

Every latex source file should be in one folder, no nested structure. 

2. Use PDFLATEX.

How: add 

```
\pdfoutput=1
```

to the first five lines of your .tex file.

3. Figures.

- Use the standard graphicx package.
- Figures can be in the format of pdf, eps, png, jpg.
- Pdf and eps are preferred. 
- If error occurs, check the filename of your figure, it is capital sensitive.
- If eps figures cause errors, try converting them to pdf.

4. References.

- Cannot use .bib file. Arxiv rejects the upload of .bib files.
- .bib file must have the same filename as .tex file. E. g. main.tex should be paired with main.bbl
Once get the .bbl file, edit .tex:
-  To access those files, compile latex source files on local machine can generate .bbl file from .bib file.
OR on sharelatex, go to “Recompile -> logs and output files-> other logs & files” , see bottom right of the screenshot:

![https://snag.gy/QfTis5.jpg](https://snag.gy/QfTis5.jpg)



```
\bibliographystyle{plain}
% \bibliography{sigproc} % don’t import bib
\input{main.bbl}               % import bbl
```

5. Upload.

- When you have a clean directory, make a zip file containing the needed files. This is what you will upload to arxiv.org

6. License.

- Select "arXiv.org perpetual, non-exclusive license to distribute this article (Minimal rights required by arXiv.org. "

7. Categorize.

- computer science: software engineering
- computer science: artificial intelligence
- computer science: neural and evolutionary computing
