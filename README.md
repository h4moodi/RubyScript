# Comic Booklet Formatter

A command-line Ruby tool that takes a folder of comic pages and reorders them into a print-ready booklet PDF. Print double-sided, fold in half, staple in the middle.

## What it does

- Normalizes all pages to a uniform size and orientation
- Pads the page count to a multiple of 4 (required for booklet printing)
- Applies booklet imposition: reorders pages so that when printed duplex and folded, they read in the correct sequence
- Exports front and back spread images per sheet, and optionally compiles everything into a single PDF

## Requirements

- Ruby
- [ImageMagick](https://imagemagick.org/) (`magick` must be available in your PATH)

## Usage

```bash
ruby booklet.rb <input_folder> [output_folder] [--pdf] [--flip180]
```

### Arguments

| Argument | Description |
|---|---|
| `input_folder` | Folder containing `.jpg` or `.png` comic pages |
| `output_folder` | Where to write output (default: `input_folder/spreads_out`) |
| `--pdf` | Compile all spreads into a single `booklet_spreads.pdf` |
| `--flip180` | Rotate all pages 180 degrees (useful for some scan orientations) |

### Example

```bash
ruby booklet.rb ~/comics/issue_01 ~/output --pdf
```

## Output

- `sheet_001_front.jpg`, `sheet_001_back.jpg` ... one pair per sheet
- `booklet_spreads.pdf` (if `--pdf` flag is used)

## Print settings

Print duplex with **flip on short edge**. Fold the stack in half and staple along the spine.

## How the imposition works

For a booklet with `N` total pages across `N/4` sheets:
- Front of sheet `i`: last unassigned page on the left, first unassigned page on the right
- Back of sheet `i`: next page on the left, second-to-last unassigned page on the right

This ensures pages read in order when the printed sheets are nested and folded.
