SRC = presen.tex

SVG= fig/ksm.pdf

CLUTTEX_OPTION = -e platex --dvipdfmx-options='-f ptex-haranoaji.map'
#CLUTTEX_OPTION += --synctex=1
#CLUTTEX_OPTION += --shell-escape --package-support=minted

FIG_PDF = $(SVG:.svg=.pdf)

TARGET = $(SRC:.tex=.pdf)

all: $(TARGET)

$(TARGET): $(SRC) $(FIG_PDF)
	cluttex $(CLUTTEX_OPTION) -o $(TARGET) $(SRC)

watch: $(FIG)
	cluttex $(CLUTTEX_OPTION) --watch -o $(TARGET) $(SRC)

overview: $(TARGET)
	pdfjam --a4paper --landscape --keepinfo --nup 6x5 --frame true --scale 1.0 --outfile overview.pdf $<

%.pdf: %.svg
	inkscape --export-type=pdf $<


clean:
	rm -rf $(shell cluttex $(CLUTTEX_OPTION) --print-output-directory $(SRC))
	rm -f $(TARGET) $(SRC:.tex=).synctex.gz $(FIG_PDF)
