SRC = fig.plu

TARGET = $(SRC:.plu=.pdf)

all: $(TARGET)

%.pdf: %.plu
	java -jar /usr/local/tools/plantuml-1.2023.13.jar -tsvg $<
	inkscape --export-type=pdf $(SRC:.plu=.svg)

watch:
	while true; do nice -19 make -j; inotifywait -e CLOSE_WRITE -e MODIFY Makefile $(SRC); done

clean:
	rm -f $(TARGET) $(SRC:.plu=.svg)
