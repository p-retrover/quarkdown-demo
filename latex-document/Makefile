# Quarkdown LaTeX Document Makefile
SOURCE = main.qd
OUT_DIR = build

.PHONY: all pdf clean

all: pdf

pdf:
	quarkdown compile $(SOURCE) --out $(OUT_DIR) --pdf --clean --allow=all

clean:
	rm -rf $(OUT_DIR)
