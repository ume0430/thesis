SRC = code.tex

TARGET = $(SRC:.tex=.pdf)

CLUTTEX_OPTION = -e platex --dvipdfmx-options='-f ptex-haranoaji.map'
CLUTTEX_OPTION += --shell-escape
CLUTTEX_OPTION += --package-support=minted

$(TARGET): $(SRC) $(FIG)
	cluttex $(CLUTTEX_OPTION) -o $(TARGET) $(SRC)

watch:
	cluttex $(CLUTTEX_OPTION) --watch -o $(TARGET) $(SRC)

clean:
	rm -rf $(shell cluttex $(CLUTTEX_OPTION) --print-output-directory $(SRC))
	rm -f $(TARGET)

