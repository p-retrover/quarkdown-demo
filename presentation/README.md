# Quarkdown Presentations: Reveal.js Guide

This project utilizes the **Reveal.js** engine to create high-performance web-based slide decks from Quarkdown source files.

## Features

- **LaTeX Support**: Native `$$` math blocks rendered via MathJax/KaTeX.
- **Mermaid Diagrams**: Support for `graph`, `pie`, and `sequence` diagrams.
- **Modular Slides**: Slides are stored in `/slides` and orchestrated in `presentation.qd`.

## Compilation

You can use the provided `Makefile` to simplify the build process:

```bash
# Build both HTML and PDF
make all

# Build only the HTML presentation (Reveal.js)
make html

# Build only the PDF version
make pdf

# Clean the build directory
make clean
```


## Advanced Formatting

### 1. Slide Breaks
Use `<<<` to separate slides. In a modular setup, this is placed in the orchestrator between `.include` calls.

### 2. Transitions
Configure transitions in the main orchestrator:
```quarkdown
.slides transition:{zoom} controls:{true}
```
Available styles: `none`, `fade`, `slide`, `zoom`.

### 3. Styling
Always use a dedicated `.css` block in the orchestrator or an external CSS file to maintain theme consistency.

## Pro Tips
- **Avoid dots in CSS**: The Quarkdown parser may mistake `.classname` for a function call. Use external CSS or carefully formatted `.css` blocks.
- **Inherit colors**: Use `color: inherit` for headers to ensure they stay visible when switching between light and dark themes.
