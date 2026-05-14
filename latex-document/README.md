# Quarkdown LaTeX Document

This project generates professional PDF documents (like research papers or reports) using the Quarkdown engine with a focus on LaTeX-style formatting and high-quality typography.

## Compilation

You can use the provided `Makefile` to simplify the build process:

```bash
# Build the PDF document
make pdf

# Clean the build directory
make clean
```

## Features

- **Modular Content**: Content is split into chunks in the `/content` directory.
- **Data-Driven**: Variables and configuration are managed in `/data`.
- **LaTeX Math**: Full support for complex math blocks via `$$`.
