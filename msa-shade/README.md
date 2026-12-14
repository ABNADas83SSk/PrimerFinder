# AlignShade

A browser based multiple sequence alignment illustrator for FASTA and CLUSTAL `.aln` files. Sequence data is processed locally in your browser.

[English app](https://abnadas83ssk.github.io/PrimerFinder/msa-shade/index_en.html) · [日本語版](https://abnadas83ssk.github.io/PrimerFinder/msa-shade/)

## Features

- FASTA and CLUSTAL alignment input; wrapped FASTA sequence lines are joined automatically
- Identity threshold shading, amino-acid groups, DNA base colors, or no background
- Editable colors and checkboxes to toggle individual amino-acid groups
- Per-sequence visibility checkboxes and reordering by drag-and-drop or arrow buttons
- Enter a residue number for each sequence; numbering excludes gaps, and the selected residue is highlighted
- Entering a marker moves the preview to its block when the full alignment or another block is shown
- Separate hand (pan), range-selection, and zoom modes
- Editable font family, font size, sequence label width, and residues per block
- Position ruler, consensus row, and resizable preview
- PNG and SVG downloads; PDF through the browser print dialog

## Use

Open `index.html` (Japanese) or `index_en.html` (English) in a modern browser, paste an alignment or select a local file, then click **Draw**. Enter a residue number in a sequence row to highlight it. The number counts residues only and ignores `-` and `.` gaps. To save a PDF, click **PDF** and choose **Save as PDF** in the print dialog.
