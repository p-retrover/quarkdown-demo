# Quarkdown Project Documentation

Welcome to the Quarkdown Document Creation Workspace. This repository contains professional templates for course syllabi, research papers, and slide presentations using the **Quarkdown** ecosystem.

## Project Structure

- `quarkdown-templates/`: Data-driven document generation (Course Syllabi, Research Papers).
- `presentation/`: High-end Reveal.js based slide decks.
- `latex-document/`: Professional LaTeX-style PDF documents.

## Core Concepts

### 1. The Modular Architecture
Instead of one large file, we use a modular approach:
- **Data (`/data`)**: Centralized configuration and variables (Title, Author, Teacher Mode).
- **Library (`/lib`)**: Reusable UI components (Lesson cards, Instructor profiles).
- **Content (`/slides` or `main.qd`)**: The actual narrative of your document.

### 2. Compilation Commands

#### Build a Web/PDF Document
```bash
cd latex-document
make pdf
```

#### Build a Slide Presentation
```bash
cd presentation
make all
```


## Creating Different Documents

### [Research Papers & Syllabi](./quarkdown-templates/README.md)
Detailed guide on creating data-driven PDF documents with custom CSS and modular components.

### [Slide Presentations](./presentation/README.md)
Guide on using Reveal.js with Quarkdown, including math (LaTeX), diagrams (Mermaid), and cinematic transitions.

### [LaTeX Documents](./latex-document/README.md)
Guide on creating professional PDF documents with LaTeX-style formatting.

---
*Last Updated: 2026-05-14*
