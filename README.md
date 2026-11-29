# Macro Matrix viva template

In Overleaf, set the main document to `main.tex` and the compiler to **pdfLaTeX**. The template builds without figure files. To compile locally from the repository root, run `pdflatex main.tex` twice.

Each presenter can edit their objective section in `main.tex`. The starter split puts the setup with speaker 1 and the discussion and conclusion with speaker 4. Allow 20 minutes total for the presentation (roughly 4–6 minutes per presenter) and 10 minutes for the viva. Add supporting slides after `\appendix`.

Place images and externally generated charts in `figures/`. Copy the Objective 1 example and replace all three arguments with the file path, caption, and source. PNG and PDF work with the same command.

```latex
\slidegraphic{figures/my-chart.png}{[Caption]}{[Source]}
```

Objective 2 shows a side-by-side layout, and Objective 3 shows a simple table.
