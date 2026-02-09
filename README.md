# UJEP PřF Beamer Theme

A custom Beamer presentation theme for Univerzita J. E. Purkyně, Přírodovědecká fakulta.

## Features

- UJEP PřF branding colors (teal accent palette)
- Custom fonts: **Geist** (titles) + **Inter** (body) bundled in `assets/fonts/`
- Configurable logos (header, title slide, closing slide)
- 16:9 aspect ratio
- Speaker notes with second-screen support
- Custom title and closing slide commands
- Footer with author, short title, and slide numbers

## Requirements

- XeLaTeX (for custom font loading via `fontspec`)
- Standard LaTeX packages: `tikz`, `pgfpages`, `etoolbox`, `graphicx`
- Optional: [just](https://github.com/casey/just) command runner

## Quick Start

```bash
# Single compile (draft)
xelatex main.tex

# Full compile (resolves references)
xelatex main.tex && xelatex main.tex

# Compile with speaker notes
xelatex '\def\withnotes{1}\input{main}'
xelatex '\def\withnotes{1}\input{main}'
```

Or using the provided justfile:

```bash
just build       # full compile
just quick       # single pass (drafts)
just notes       # compile with speaker notes
just watch       # rebuild on changes
just present     # compile notes + launch pdfpc
just clean       # remove auxiliary files
just cleanall    # remove auxiliary files + PDFs
```

## Usage

```latex
\documentclass[aspectratio=169, 12pt]{beamer}
\usepackage{beamerthemeujep}

\title{Your Title}
\shorttitle{Short Title}
\subtitle{Subtitle}
\author{Author Name}
\institute{Institute}
\date{\today}

\begin{document}
\titleslide

\begin{frame}{Slide Title}
  Content here.
\end{frame}

\closingslide{Thank You}{Questions?}
\end{document}
```

## Theme Commands

| Command | Description |
|---|---|
| `\titleslide` | Renders the branded title slide |
| `\closingslide{Main}{Sub}` | Renders the teal closing slide |
| `\shorttitle{...}` | Sets the short title shown in the footer |
| `\setheaderlogo{path}` | Override the header logo |
| `\settitlelogo{path}` | Override the title slide logo |
| `\setcloselogo{path}` | Override the closing slide logo |

## Project Structure

```
.
├── main.tex              # Example presentation
├── beamerthemeujep.sty   # Theme definition
├── justfile              # Build commands
└── assets/
    ├── fonts/            # Geist + Inter font files (.otf)
    └── logos/            # UJEP logo variants
```

## License

Internal use at UJEP Přírodovědecká fakulta.
