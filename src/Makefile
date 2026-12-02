PROJECTS = ainfty-geometry dgla-stack micro what-math pde m 
.PHONY: all
all: $(PROJECTS:%=%.pdf)

%.pdf : %.tex 
	latexmk -pdf $<
#	pdflatex $*
#	@if [ -f $*.bib ]; then biber $*; fi
#	pdflatex $*
#	pdflatex $*


clean :
	rm *aux *bbl *bcf *blg *log *out *xml *pdf *fls *fdb_latexmk

