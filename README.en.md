# CoppeBibLaTeX 2.0.0

[Documentação em português](README.md)

CoppeBibLaTeX provides the [CoppeTeX](https://github.com/COPPE-UFRJ/CoppeTeX) citation and bibliography styles for BibLaTeX and Biber. It supports two citation systems.

| System | Options |
| --- | --- |
| Author–date | `style=ufrj`, `datamodel=ufrj` |
| Numeric, in order of first citation | `style=ufrj-numeric`, `datamodel=ufrj` |

## Installation

1. Copy the .bbx, .cbx, .dbx, and .lbx files from the repository root to the folder containing your main document.
2. Add a .bib file to your project and point `\addbibresource` to it. The example below uses [exemplo.bib](exemplo.bib).
3. Compile with LaTeX and Biber. In Overleaf, upload the files to your project and compile with `backend=biber`.

The CoppeTeX ufrj class already loads the bibliography styles. Use the numbers class option for numeric citations and add your bibliography database and reference list as usual.

## Complete example

Save as paper.tex.

    \documentclass{article}
    \usepackage[T1]{fontenc}
    \usepackage[english]{babel}
    \usepackage[backend=biber,style=ufrj,datamodel=ufrj]{biblatex}
    \addbibresource{exemplo.bib}

    \begin{document}
    \textcite{book-example} introduces the topic.
    For a specific passage, see \parencite[147]{article-example}.

    \printbibliography
    \end{document}

For numeric citations, change `style=ufrj` to `style=ufrj-numeric` and keep `datamodel=ufrj`. See [exemplo-autor-data.tex](exemplo-autor-data.tex) and [example-numeric.tex](example-numeric.tex).

From the project folder, run the following commands.

    pdflatex paper.tex
    biber paper
    pdflatex paper.tex
    pdflatex paper.tex

You can use lualatex in place of pdflatex. Pass only the document basename to Biber. If citations show entry keys, check the path to the .bib file and look for Biber errors in paper.blg. Use BibLaTeX and Biber from the same TeX distribution.

## Languages and citation commands

Load Babel before BibLaTeX. The styles select the localization files for brazilian and english automatically. For other supported languages, load the language in Babel and add the corresponding line after loading BibLaTeX.

| Babel language | Mapping |
| --- | --- |
| spanish | `\DeclareLanguageMapping{spanish}{spanish-ufrj}` |
| french | `\DeclareLanguageMapping{french}{french-ufrj}` |
| italian | `\DeclareLanguageMapping{italian}{italian-ufrj}` |

Use `\textcite` for a citation in running text, `\parencite` for a parenthetical citation, and `\printbibliography` for the reference list. The `natbib=true` option also makes `\citet` and `\citep` available.

## Migration and maintenance

Replace `style=coppe` with `style=ufrj`, or `style=coppe-numeric` with `style=ufrj-numeric`. Set `datamodel=ufrj` in both cases, update the style files, clear the document auxiliary files, and rebuild. Prefer standard BibLaTeX fields such as author, title, and location for new entries. The data model and entry mappings come from CoppeTeX.

- [exemplo.bib](exemplo.bib) contains entries used by the CoppeTeX examples.
- [referencias.bib](referencias.bib) is the bibliography template for a new project.
- [ufrj.bib](ufrj.bib) is the CoppeTeX manual's bibliography database.

Edit [coppebiblatex.dtx](coppebiblatex.dtx) to maintain the project. DocStrip generates the styles, databases, and examples. The bibliography modules come from src/ufrj.dtx in CoppeTeX revision 3bb55148ec6816f34573d3bc29a65ac241fe4027.

    luatex coppebiblatex.ins
    lualatex coppebiblatex.dtx
    lualatex coppebiblatex.dtx

The last pass updates the bilingual manual's table of contents. See the [GPLv3 license](LICENSE).
