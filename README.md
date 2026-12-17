# hangtag-gen

Generate **print-ready hang tag and label PDFs** from a CSV or JSON file, and work out how many tags fit on a printing sheet (ups) and how much paper is wasted.

Built from real garment-label print workflows: one spreadsheet in, a PDF out that you can send straight to the plate or press.

## Features

- **CSV / JSON input**: brand, style, size, colour, fabric, price, barcode, and `qty` to repeat a tag
- **Code 128 barcodes** drawn as vector graphics
- **Two output modes**
  - `single`: one tag per page, with bleed and crop marks
  - `sheet`: tags imposed on a printing sheet (A4, A3, A3+, SRA3, 12x18 or any custom size)
- **Layout calculator**: picks normal or rotated orientation for the most ups, reports wastage
- Custom colours and your own TrueType fonts
- Pure Python, one dependency ([ReportLab](https://www.reportlab.com/))

## Install

```bash
git clone https://github.com/<your-username>/hangtag-gen.git
cd hangtag-gen
pip install -e .
```

Requires Python 3.9+.

## Quick start

```bash
# one tag per page, 50x90 mm, 3 mm bleed, crop marks
hangtag make examples/tags.csv -o tags.pdf

# impose on an A3 sheet (rotates automatically if that fits more)
hangtag make examples/tags.csv -o sheet.pdf --mode sheet --sheet A3 --cut-lines

# just calculate ups and wastage
hangtag layout --sheet 12x18 --tag 50x90 --bleed 3
```

Example output of `layout`:

```
Sheet:    304.8 x 457.2 mm
Tag:      50 x 90 mm (bleed 3 mm, gap 6 mm)
Layout:   4 x 4 = 16 ups
Wastage:  48.3%
```

## Input format

CSV (UTF-8) with a header row. All columns are optional; unknown columns are ignored.

| column    | meaning                                            |
|-----------|----------------------------------------------------|
| `brand`   | printed in the header band                         |
| `style`   | style / article number                             |
| `size`    | shown large in the size box                        |
| `color`   | colour name                                        |
| `fabric`  | fabric composition                                 |
| `price`   | printed as-is, include the currency (e.g. `Rs. 2499`) |
| `barcode` | Code 128 value, ASCII only                         |
| `qty`     | how many copies of this tag (default 1)            |

JSON works too: either a list of objects or `{"tags": [...]}`. See `examples/`.

## Options

```
hangtag make INPUT [-o OUTPUT] [--tag WxH] [--mode single|sheet] [--sheet SIZE]
                   [--bleed MM] [--gap MM] [--margin MM] [--no-rotate]
                   [--no-crop-marks] [--cut-lines]
                   [--bg HEX] [--fg HEX] [--accent HEX]
                   [--font FILE.ttf] [--font-bold FILE.ttf]
```

- Tag sizes are trim sizes in millimetres. The built-in design needs at least **40 x 80 mm**.
- Default bleed is 3 mm in `single` mode and 0 in `sheet` mode.
- On a sheet, the gap between tags is never smaller than twice the bleed, so one tag's bleed cannot cover its neighbour.

## Limitations

- Built-in fonts are Latin only. For other scripts pass a TrueType font with `--font`. Right-to-left shaping (Urdu, Arabic) is not implemented yet.
- Output is RGB. Convert to CMYK in your prepress tool if your printer requires it.
- One built-in tag design for now.

## Roadmap

- Custom tag templates (JSON layout files)
- Logo / image support
- QR codes and EAN-13
- Urdu / Arabic text shaping
- CMYK output

## Development

```bash
pip install -e ".[dev]"
pytest
```

Issues and pull requests are welcome.

## License

[MIT](LICENSE)
