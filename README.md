# CoppeBibLaTeX 2.0.0

[English documentation](README.en.md)

O CoppeBibLaTeX reúne os estilos de citação e de referências do [CoppeTeX](https://github.com/COPPE-UFRJ/CoppeTeX) para uso com BibLaTeX e Biber. Há dois sistemas de chamada.

| Sistema | Opções |
| --- | --- |
| Autor-data | `style=ufrj`, `datamodel=ufrj` |
| Numérico, na ordem da primeira citação | `style=ufrj-numeric`, `datamodel=ufrj` |

## Instalação

1. Copie os arquivos .bbx, .cbx, .dbx e .lbx da raiz deste repositório para a pasta do seu documento principal.
2. Coloque sua base .bib na pasta do projeto e indique o caminho com `\addbibresource`. No exemplo abaixo, use a base [exemplo.bib](exemplo.bib).
3. Compile com LaTeX e Biber. No Overleaf, envie os arquivos para o projeto e compile com `backend=biber`.

Se o seu documento usa a classe ufrj do CoppeTeX, a classe já carrega os estilos. Use a opção numbers da classe para citações numéricas e declare sua base e a lista de referências normalmente.

## Exemplo completo

Salve como trabalho.tex.

    \documentclass{article}
    \usepackage[T1]{fontenc}
    \usepackage[brazilian]{babel}
    \usepackage[backend=biber,style=ufrj,datamodel=ufrj]{biblatex}
    \addbibresource{exemplo.bib}

    \begin{document}
    \textcite{book-example} apresenta o tema.
    Para uma passagem específica, veja \parencite[147]{article-example}.

    \printbibliography
    \end{document}

Para o sistema numérico, troque `style=ufrj` por `style=ufrj-numeric` e mantenha `datamodel=ufrj`. Veja os arquivos [exemplo-autor-data.tex](exemplo-autor-data.tex) e [example-numeric.tex](example-numeric.tex).

Na linha de comando, execute na pasta do projeto.

    pdflatex trabalho.tex
    biber trabalho
    pdflatex trabalho.tex
    pdflatex trabalho.tex

Você pode substituir pdflatex por lualatex. Passe a Biber o nome do documento sem a extensão. Se as citações aparecerem como chaves, confira se o arquivo .bib está no caminho indicado e se Biber terminou sem erros no arquivo trabalho.blg. Use BibLaTeX e Biber da mesma distribuição TeX.

## Idiomas e comandos

Carregue Babel antes de BibLaTeX. Os estilos selecionam os arquivos de localização de brazilian e english automaticamente. Para os outros idiomas, carregue o idioma desejado em Babel e acrescente a linha correspondente ao preâmbulo, depois de carregar BibLaTeX.

| Idioma no Babel | Mapeamento |
| --- | --- |
| spanish | `\DeclareLanguageMapping{spanish}{spanish-ufrj}` |
| french | `\DeclareLanguageMapping{french}{french-ufrj}` |
| italian | `\DeclareLanguageMapping{italian}{italian-ufrj}` |

Use `\textcite` para integrar a citação ao texto, `\parencite` para uma citação entre parênteses e `\printbibliography` para imprimir as referências. Com `natbib=true`, também ficam disponíveis `\citet` e `\citep`.

## Migração e manutenção

Em instalações antigas, substitua `style=coppe` por `style=ufrj`, ou `style=coppe-numeric` por `style=ufrj-numeric`. Use `datamodel=ufrj` nos dois casos, atualize os arquivos de estilo, limpe os arquivos auxiliares do documento e recompile. Prefira campos como author, title e location nas novas referências. O modelo de dados e os mapeamentos de entradas vêm do CoppeTeX.

- [exemplo.bib](exemplo.bib) reúne as entradas dos exemplos do CoppeTeX.
- [referencias.bib](referencias.bib) é a base de partida do modelo de trabalho.
- [ufrj.bib](ufrj.bib) é a base bibliográfica do manual do CoppeTeX.

A fonte editável é [coppebiblatex.dtx](coppebiblatex.dtx). Os estilos, as bases e os exemplos são extraídos com DocStrip. Os blocos bibliográficos vieram de src/ufrj.dtx do CoppeTeX, revisão 3bb55148ec6816f34573d3bc29a65ac241fe4027.

    luatex coppebiblatex.ins
    lualatex coppebiblatex.dtx
    lualatex coppebiblatex.dtx

O último passo atualiza o sumário do manual bilíngue. Consulte a [licença GPLv3](LICENSE).
