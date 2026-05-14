# Quarkdown Templates: Syllabi & Papers

This project focuses on generating professional PDF and Web documents from a centralized data source.

## How it Works

The system uses an **Orchestrator** (`main.qd`) that pulls in data and components to build the final document.

### 1. Variables & Configuration
Located in `data/config.qd`. Use this to toggle global states:
- `isTeacherMode`: Set to `true` to show hidden instructor notes in the PDF.
- `accentColor`: Controls the primary brand color throughout the document.

### 2. Custom Components
Located in `lib/components.qd`. Components are functional blocks:
- `.lesson()`: Formats course modules with consistent UI.
- `.instructor()`: Creates a premium bio section.

### 3. Compilation to PDF
To generate a professional PDF:
```bash
quarkdown compile main.qd --out build --pdf --clean --allow=all
```
The PDF is generated using a headless browser engine, ensuring that all CSS and Google Fonts are rendered with print-perfect resolution.

## Best Practices
- **Use Semantic HTML**: Wrap your content in meaningful containers.
- **Variables first**: Never hardcode a name or date; always use a variable from `config.qd`.
