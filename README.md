# Tesis: Generación de Modelos Django ORM a partir de Modelos Conceptuales (Idioms)

## Requisitos previos

* Distribución LaTeX instalada con **TeX Live** o **MiKTeX** (`pdflatex` y `biber`).
* Paquetes de LaTeX utilizados en el preámbulo (`babel` en español, `csquotes`, `biblatex` con `biblatex-apa`, `listings`, `titlesec`, `hyperref`, `graphicx`, `booktabs`, `tabularx`, etc.).
* *(Opcional)* **PlantUML** si vas a regenerar diagramas `.puml` a `.pdf` o `.png`.

---

## Compilación del documento (APA 7 + `biblatex` / `biber`)

Como el proyecto usa `biblatex` con `backend=biber` y referencias cruzadas (`\ref`, `\label`, `\pageref`), es necesario ejecutar **Biber** entre pasadas de `pdflatex`.

### En terminal (desde la raíz del proyecto)

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
