# FORM-IC-01 · Microservicios en Monzo

**Estudiante:** Kevin Leonel Garcia Bazurto  
**Asignatura:** Aplicaciones Distribuidas · Séptimo A · UTEQ

## Tema

Reversiones automáticas de despliegues con Argo Rollouts en la plataforma de microservicios de Monzo y su aplicación al PFC RTV.

## Fuentes

- Caso oficial de Monzo, de W. Sewell y J. Pallamidessi (2022). [Argo Rollouts at scale](https://monzo.com/blog/2022/11/02/argo-rollouts-at-scale)
- M. Söylemez, B. Tekinerdogan y A. Kolukısa Tarhan, “Challenges and Solution Directions of Microservice Architectures: A Systematic Literature Review,” Applied Sciences, vol. 12, n.º 11, art. 5507, 2022. [DOI](https://doi.org/10.3390/app12115507)
- M. G. de Almeida y E. D. Canedo, “Authentication and Authorization in Microservices Architecture: A Systematic Literature Review,” Applied Sciences, vol. 12, n.º 6, art. 3023, 2022. [DOI](https://doi.org/10.3390/app12063023)

## Compilación

Archivo principal previsto: `analisis.tex`. Compilador: pdfLaTeX. Bibliografía: Biber con BibLaTeX IEEE.

Dependencias: MiKTeX o TeX Live, babel con español, inputenc, fontenc, lmodern, geometry, microtype, graphicx, xcolor, pgf/tikz, enumitem, csquotes, biblatex, biblatex-ieee e hyperref.

Al incorporar el informe y sus capturas, ejecutar desde la raíz del repositorio

```sh
pdflatex -interaction=nonstopmode -halt-on-error analisis.tex
biber analisis
pdflatex -interaction=nonstopmode -halt-on-error analisis.tex
pdflatex -interaction=nonstopmode -halt-on-error analisis.tex
```
