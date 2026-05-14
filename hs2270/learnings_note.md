# Quarkdown Presentation: PDF & Asset Learnings

This document summarizes the technical challenges and findings discovered while building the **HS2270: Leading After the Founder** presentation, specifically focusing on PDF generation and asset management.

## 1. The PDF Asset "Blindness"
### The Issue
Headless browsers used by Quarkdown's PDF engine often fail to resolve local images during the print-to-PDF stream, even if they appear correctly in the HTML preview.

### Findings
- **Path Sensitivity**: Quarkdown's internal media tracker is highly sensitive. Images must be stored in a directory relative to the `.qd` file that calls them. For slides in `/slides/*.qd`, images should be in `/slides/images/`.
- **Filename Conflicts**: Special characters in filenames (parentheses, spaces, URL-encoded symbols) frequently break the headless PDF renderer.
- **Manual HTML vs Native**: Using raw `.html { <img src="..."> }` bypasses Quarkdown's resource registration. Native Markdown syntax `![alt](url)` is preferred as it registers the asset with the compiler.

## 2. The PDF "Discolored Margin" Bug
### The Issue
PDFs often render with a grey or white "second layer" or "border" around the content, even when a global dark gradient is applied.

### Findings
- **Browser Print Defaults**: Browsers inject a default white margin during print.
- **CSS Hierarchy Overload**: Attempting to force gradients on multiple layers (`html`, `body`, `.reveal-viewport`) causes overlapping semi-transparent boxes.
- **The "Solid Fill" Fix**: For reliable PDF bleed, use a **solid background color** (e.g., `#0f172a`) in the `@media print` rule instead of a gradient. This ensures the engine paints to the absolute pixel edge of the document.

## 3. Automation & Workflow
- **Makefile**: Manual folder copying into `build/` is unreliable as Quarkdown frequently wipes the output directory. A `Makefile` ensures a consistent state by compiling and then injecting necessary assets into the build folder before the PDF renderer starts.

## 4. Current Blockers (Unresolved)
- Despite resolving "Media cannot be resolved" errors, the headless PDF engine still intermittently fails to capture images. 
- **Next Step Theory**: This is likely a race condition where the PDF capture starts before the local filesystem resolves the binary data. Future attempts should investigate a "load delay" or using a local `lib/` folder that Quarkdown natively protects.

---
*Date: 2026-05-14*
*Project: quarkdown-demo/hs2270*
