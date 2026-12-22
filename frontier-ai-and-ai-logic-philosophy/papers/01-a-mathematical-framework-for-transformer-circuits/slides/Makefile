TECTONIC ?= tectonic

.PHONY: all clean

all: slides.pdf

slides.pdf: slides.tex
	$(TECTONIC) slides.tex

clean:
	rm -f slides.pdf slides.log slides.aux slides.out slides.toc slides.nav slides.snm
