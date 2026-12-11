# Resume Generator Guide

This project generates professional resume formats from a single markdown source. It supports multiple output formats including interactive flipbook decks and PDF exports.

## Overview

- **Source file**: `Minh_Resume_source.md` (master resume in markdown)
- **Paged source**: `Minh_Resume_for_web.md` (page-delimited landscape format for flip decks)
- **Output formats**: Interactive HTML flipbooks, PDFs, and static HTML pages

## Prerequisites

- **Python 3.15+** (included in this setup)
- **Microsoft Edge** or **Google Chrome** (required for PDF export)
- No additional Python packages required (stdlib only)

## Quick Start

### 1. Generate FPT-Themed PDF Resume (Recommended)

```bash
py resume-generator/resume-generator.py resume-fpt-pdf-file
```

This generates:
- `resume-fpt-style.html` - Interactive HTML version
- `resume-fpt.pdf` - Professional PDF file

### 2. Generate Vintage-Themed PDF Resume

```bash
py resume-generator/resume-generator.py resume-vintage-pdf-file
```

This generates:
- `resume-vintage-style.html` - Interactive HTML version
- `resume-vintage.pdf` - Vintage PDF file

### 3. Generate Interactive Flipbook Decks

#### FPT-Themed Flip Deck
```bash
py resume-generator/resume-generator.py resume-fpt-slide
```

Generates: `resume-fpt-slides.html` - Open directly in a browser. Use arrow keys, scroll, or drag to flip pages.

#### Vintage-Themed Flip Deck
```bash
py resume-generator/resume-generator.py resume-vintage-slide
```

Generates: `resume-vintage-slides.html` - Open directly in a browser.

## All Available Commands

| Command | Output | Type |
|---------|--------|------|
| `resume-fpt-slide` | `resume-fpt-slides.html` | Interactive flipbook with FPT branding |
| `resume-vintage-slide` | `resume-vintage-slides.html` | Interactive flipbook with vintage theme |
| `resume-fpt-pdf` | `resume-fpt-style.html` | Scrollable single-page HTML (FPT theme) |
| `resume-fpt-pdf-file` | `resume-fpt-style.html` + `resume-fpt.pdf` | HTML + PDF export (FPT theme) |
| `resume-vintage-pdf-file` | `resume-vintage-style.html` + `resume-vintage.pdf` | HTML + PDF export (Vintage theme) |

## Workflow: Markdown → Output

### 1. **Edit Master Resume** (`.docx` to `.md`)

If you update the resume in Word format:

```bash
py resume-generator/docx-to-markdown.py --docx "path/to/Minh_Resume_CPlusPlus.docx" --md "Minh_Resume_source.md"
```

Or use defaults:
```bash
py resume-generator/docx-to-markdown.py
```

### 2. **Convert to Landscape Format** (for flip decks)

If you need to regenerate the landscape-paged version:

```bash
py resume-generator/markdown-to-pages.py
```

This generates: `Minh_Resume_for_web.md`

### 3. **Generate Final Outputs**

Run any of the generation commands above.

## Directory Structure

```
resume/
├── README.md                           # This file
├── Minh_Resume_source.md              # Master resume (vertical/PDF style)
├── Minh_Resume_for_web.md             # Landscape paged format (for flip decks)
├── Minh_Resume_CPlusPlus.docx         # Word source document
├── resume-fpt-style.html              # FPT PDF-style output
├── resume-fpt.pdf                     # FPT PDF export
├── resume-fpt-slides.html             # FPT flipbook
├── resume-vintage-style.html          # Vintage PDF-style output
├── resume-vintage.pdf                 # Vintage PDF export
├── resume-vintage-slides.html         # Vintage flipbook
├── page-turn/                         # Page-turn library (self-contained flipbook engine)
├── resume-generator/
│   ├── resume-generator.py            # Main generator script
│   ├── docx-to-markdown.py            # Convert Word to markdown
│   ├── markdown-to-pages.py           # Convert to landscape paged format
│   └── assets/
│       ├── fpt-logo.png               # FPT company logo
│       └── fpt-theme-colors.md        # FPT color scheme
└── page-turn/                         # Flipbook library (auto-generated)
    ├── page-turn.global.js
    ├── src/
    │   ├── index.js
    │   ├── element.js
    │   ├── page-turn.js
    │   ├── curl.js
    │   └── styles.js
    ├── package.json
    └── README.md
```

## Markdown Format Conventions

The markdown source (`Minh_Resume_source.md`) follows these conventions:

### Header & Contact
```markdown
# Your Name

City, Country
Phone: xxx | Email: <your@email.com>
[LinkedIn](url) | [Website](url) | [GitHub](url)

---
```

### Sections
```markdown
## Section Title

---
```

### Education
```markdown
## Education

**University Name** — Graduation Date
*Degree Details*
```

### Experience
```markdown
## Professional Experience

### Company Name — City, Country
**Job Title** · Start Date – End Date

Introduction paragraph about your role.

**Achievement Category**
- Bullet point 1
- Bullet point 2
```

### Projects
```markdown
## Individual Projects & Award

**Project Title**

Description paragraph.

- Achievement 1
- Achievement 2
```

### Skills/Tools
```markdown
## Software Tools

- Skill/Tool 1, Skill 2, Skill 3
- Language 1, Framework 2
```

### Background
```markdown
## Domain-Specific Background

- **Category 1:** Description
- **Category 2:** Description
```

## Customization

### Change Colors (FPT Theme)
Edit `resume-generator/assets/fpt-theme-colors.md`:

```css
--fpt-bg: #f5f5f5;
--fpt-text: #333333;
--fpt-dark-blue: #0046A0;
--fpt-orange: #F76D3F;
--fpt-green: #00B050;
--fpt-light-blue: #4472C4;
--fpt-border: #D9D9D9;
--fpt-gray: #808080;
```

### Change Logo
Replace `resume-generator/assets/fpt-logo.png` with your company logo.

### Add Environment Variable (Optional)
Point to page-turn library location:

```bash
set PAGE_TURN_DIR=C:\path\to\page-turn
```

## Features

### FPT Theme
- Professional corporate design
- Blue and orange branding
- Optimized for formal job applications
- Clean typography with Segoe UI

### Vintage Theme
- Elegant, retro-inspired design
- Warm color palette (teal, gold, rust)
- Serif fonts (Zilla Slab)
- Sophisticated styling

### Interactive Flipbook Decks
- Smooth page-turn animation
- Keyboard navigation (arrow keys)
- Scroll wheel support
- Touch swipe gestures
- Fully self-contained (open directly from file system)

### PDF Export
- Uses Chrome/Edge DevTools Protocol
- No headers/footers
- Customizable margins
- 8.5" × 11" letter size
- Professional print quality

## Troubleshooting

### "No Edge/Chrome found — cannot generate PDF automatically"
- **Solution**: Install Microsoft Edge or Google Chrome
- The script searches: `C:\Program Files\Microsoft\Edge\Application\msedge.exe`
- And: `C:\Program Files\Google\Chrome\Application\chrome.exe`

### "Minh_Resume_for_web.md not found"
- **Solution**: Run `py resume-generator/markdown-to-pages.py` first
- This converts the master markdown to landscape paged format

### "FPT theme/logo assets not found"
- **Solution**: Ensure files exist in `resume-generator/assets/`:
  - `fpt-theme-colors.md`
  - `fpt-logo.png`

### PDF looks broken or incomplete
- **Solution**: 
  1. Check that Edge/Chrome opens properly
  2. Try again (sometimes browser startup timing causes issues)
  3. Verify HTML file opens correctly in browser first

## Usage Examples

### Full workflow from Word to PDF:
```bash
py resume-generator/docx-to-markdown.py
py resume-generator/markdown-to-pages.py
py resume-generator/resume-generator.py resume-fpt-pdf-file
```

### Generate all outputs at once:
```bash
@echo off
cd resume-generator
echo Generating FPT PDF...
py resume-generator.py resume-fpt-pdf-file
echo Generating Vintage PDF...
py resume-generator.py resume-vintage-pdf-file
echo Generating FPT Flipbook...
py resume-generator.py resume-fpt-slide
echo Generating Vintage Flipbook...
py resume-generator.py resume-vintage-slide
echo Done!
```

### Quick PDF regeneration (if HTML unchanged):
```bash
py resume-generator/resume-generator.py resume-fpt-pdf-file
```

## Technical Details

### Python Scripts

#### `resume-generator.py`
Main generator. Converts markdown to HTML/PDF.

**Output formats:**
- Vertical PDF-style HTML
- Interactive flipbook HTML
- PDF via Chrome/Edge (DevTools Protocol)

#### `docx-to-markdown.py`
Converts Word `.docx` files to markdown. No dependencies (uses stdlib `zipfile` + `xml.etree`).

**Usage:**
```bash
py docx-to-markdown.py [--docx INPUT.docx] [--md OUTPUT.md]
```

#### `markdown-to-pages.py`
Splits master markdown into page-delimited landscape format for flipbooks.

**Usage:**
```bash
py markdown-to-pages.py [--md INPUT.md] [--out OUTPUT.md]
```

### HTML/CSS Structure

- **FPT PDF**: Responsive single-page scrollable layout
- **FPT Flipbook**: Landscape page-turn animation with page-turn library
- **Vintage**: Custom CSS grid layouts with serif typography
- All themes include print-friendly CSS media queries

### PDF Generation

Uses Chrome/Edge **DevTools Protocol** (not Puppeteer):
- Launches browser in headless mode
- Establishes WebSocket connection
- Navigates to HTML file
- Calls `Page.printToPDF` method
- Downloads base64-encoded PDF
- Saves to disk

## Support

For issues or enhancements, check:
- Markdown formatting in source file
- Font availability (Google Fonts preloaded for Vintage theme)
- Browser compatibility (modern Edge/Chrome required for PDF)
- File path permissions

---

**Last Updated**: 2026-12-11
