# CLAUDE.md - Hive Whitepaper Repository

## Project Overview

This repository contains the official **Hive Whitepaper** and **Technical Vision** documents for the Hive blockchain ecosystem. Hive is a decentralized blockchain built on Delegated Proof of Stake (DPoS) protocol, designed for scalability, content storage, and fee-less transactions. The project was created as an independent fork of the Steem blockchain in February 2020.

This is a documentation-only repository with no executable code.

## Tech Stack

- **LaTeX** - Primary document format (revtex4-1 document class)
- **BibTeX** - Bibliography system (utphys.bst style)
- **Markdown** - Technical Vision document and README
- **PDF** - Compiled output documents

## Directory Structure

```
├── README.md                    # Project overview and contributing guidelines
├── whitepaper/                  # Main whitepaper LaTeX source files
│   ├── main.tex                 # Master LaTeX document
│   ├── 1introduction.tex        # Introduction section
│   ├── 2assets.tex              # HIVE, HBD, HP, Resource Credits, Delegation
│   ├── 3technical.tex           # Block production, consensus, DPoS, security
│   ├── 4development.tex         # Development and integration
│   ├── 5ecosystem.tex           # Ecosystem growth and monetization
│   ├── 6conclusion.tex          # Conclusion
│   ├── bib.bib                  # Bibliography references
│   ├── utphys.bst               # BibTeX bibliography style
│   └── Hive_Whitepaper.pdf      # Compiled whitepaper
└── technical-vision/            # Technical vision documents
    ├── technicalvision.md       # Technical vision in Markdown
    └── infographic.pdf          # Visual infographic
```

## Development Commands

**Building the whitepaper:**
```bash
cd whitepaper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Any standard LaTeX compiler works. An online version is available on [Overleaf](https://www.overleaf.com/read/crsmprsmtmxj).

## Key Files

| File | Purpose |
|------|---------|
| `whitepaper/main.tex` | Master LaTeX document that includes all sections |
| `whitepaper/bib.bib` | Bibliography references |
| `technical-vision/technicalvision.md` | Technical vision roadmap document |
| `README.md` | Contributing guidelines and project overview |

## Coding Conventions

**LaTeX conventions:**
- Modular structure: Each section in separate `.tex` file, included via `\input{filename}`
- Custom comment command: `\mycomment{}` for inline review comments (magenta text)
- Use `\cite{key}` for bibliography references
- Section hierarchy: `\section`, `\subsection`, `\subsubsection`

**Contributing process:**
1. Open an Issue (not a merge request)
2. Label with section name or "general" for holistic changes
3. No merge requests during draft review phase

## CI/CD Notes

No CI/CD pipeline is configured for this repository. It is a pure documentation project without automated builds or tests.
