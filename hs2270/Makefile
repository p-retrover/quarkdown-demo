# Project Variables
SOURCE = presentation.qd
OUT_DIR = build
DOC_NAME = Untitled-Quarkdown-Document

.PHONY: all html pdf clean

all: html pdf

html:
	quarkdown compile $(SOURCE) --out $(OUT_DIR) --allow=all

pdf:
	quarkdown compile $(SOURCE) --out $(OUT_DIR) --pdf --allow=all

clean:
	rm -rf $(OUT_DIR)
