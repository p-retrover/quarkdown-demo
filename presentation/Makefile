# Quarkdown Presentation Makefile
SOURCE = presentation.qd
OUT_DIR = build

.PHONY: all html pdf clean

all: html pdf

html:
	quarkdown compile $(SOURCE) --out $(OUT_DIR) --clean --allow=all

pdf:
	quarkdown compile $(SOURCE) --out $(OUT_DIR) --pdf --allow=all

clean:
	rm -rf $(OUT_DIR)
