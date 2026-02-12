## Build

Live-recompile on save:

```
latexmk -pdf -pvc cv.tex
```

Single compile:

```
pdflatex cv.tex
```

## Workflow

- Edit `cv.tex` directly
- `latexmk -pdf -pvc` watches for changes and recompiles automatically
- `pdflatex` is available for one-off builds (e.g. checking page count from CLI)
