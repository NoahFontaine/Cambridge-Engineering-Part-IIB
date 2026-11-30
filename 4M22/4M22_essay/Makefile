.PHONY: all essay outline clean

all: essay outline

essay: | build
	latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error -outdir=build essay.tex

outline: | build
	latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error -outdir=build outline.tex

build:
	mkdir -p build

clean:
	latexmk -C -outdir=build essay.tex outline.tex
