# Building the manuscript

The entry point is [source/Successive.tex](source/Successive.tex). The 16 LaTeX files include the bibliography and a figure drawn with TikZ. The build requires pdfLaTeX and a TeX distribution with the AMS article class, AMS fonts, Latin Modern, Microtype, Geometry, Booktabs, Mathtools, MathRSFS, Hyperref, Bookmark and PGF/TikZ. The manuscript uses no external figures or BibTeX step.

Run these commands in a POSIX shell from the repository root. Three passes resolve the table of contents and cross-references. The commands write the rebuilt PDF and auxiliary files in the source directory and leave the [supplied PDF](Successive.pdf) unchanged.

~~~sh
(
    set -eu
    cd source
    export TZ=UTC FORCE_SOURCE_DATE=1 SOURCE_DATE_EPOCH=1797811200
    export openin_any=p openout_any=p
    for pass in 1 2 3
    do
        pdflatex -no-shell-escape -halt-on-error -interaction=nonstopmode -recorder Successive.tex
    done
)
~~~

The result is `source/Successive.pdf`. The supplied 67-page PDF was built with pdfTeX 1.40.26 (TeX Live 2025/dev/Debian). Identical bytes require the same TeX distribution, packages, fonts and timestamp. With that environment, compare the two files from the repository root.

~~~sh
cmp Successive.pdf source/Successive.pdf
~~~
