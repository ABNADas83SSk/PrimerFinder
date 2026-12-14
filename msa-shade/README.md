# AlignShade

A browser based multiple sequence alignment illustrator for FASTA and CLUSTAL `.aln` files. Load an alignment, customize residue colors and typography, choose a region, then export the figure as PNG, SVG, or PDF (through the browser print dialog).

## Features

- FASTA and CLUSTAL alignment input; wrapped FASTA sequence lines are concatenated automatically
- Identity threshold shading, amino acid groups, DNA base colors, or no background
- Editable colors and per-group checkboxes for amino acid coloring
- Separate hand (pan), range-selection, and zoom modes
- Editable font family, font size, sequence label width, and residues per block
- Ruler, consensus row, and resizable preview viewport
- PNG and SVG downloads; PDF via Print / Save as PDF
- All parsing and rendering runs locally in the browser; sequence data is not uploaded

## Use

Open `index.html` in a modern browser, paste an alignment or choose a local file, then click **Draw**. For a PDF, use **PDF** and select **Save as PDF** in the print dialog.
