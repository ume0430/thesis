SRC = y000000abs.tex
SVG = fig/ksm.svg


CLUTTEX_OPTION = -e platex --bibtex=pbibtex --dvipdfmx-options='-f ptex-haranoaji.map'
# CLUTTEX_OPTION += --synctex=1

FIG_PDF = $(SVG:.svg=.pdf)

TARGET = $(SRC:.tex=.pdf)

$(TARGET): $(SRC) $(FIG_PDF)
	BSTINPUTS=$(CURDIR) cluttex $(CLUTTEX_OPTION) -o $(TARGET) $(SRC)

watch: $(FIG_PDF)
	BSTINPUTS=$(CURDIR) cluttex $(CLUTTEX_OPTION) --watch -o $(TARGET) $(SRC)

%.pdf: %.svg
	inkscape --export-type=pdf $<


clean:
	rm -rf $(shell cluttex $(CLUTTEX_OPTION) --print-output-directory $(SRC))
	rm -f $(TARGET) $(SRC:.tex=).synctex.gz $(FIG_PDF)
