# USGC Invoice (Quarto Edition)

This project recreates the [U.S. Graphics Company invoice template](https://github.com/usgraphics/usgc-invoice) using Quarto. It keeps the original LaTeX look-and-feel, but wraps the layout in an executable document so totals, tables, and metadata can be driven from external data files.

## Project layout

- `usgc-invoice.qmd` – standalone example with all data embedded in the Python chunk.
- `invoice-data.json` – canonical invoice metadata (company details, client info, invoice numbers, etc.).
- `usgc-invoice.pdf` – rendered output.

## Prerequisites

1. [Quarto](https://quarto.org/docs/get-started/) with the PDF toolchain (`xelatex`) available.
2. Python 3 with the IPython kernel (Quarto executes the Python chunk via Jupyter).

## Rendering

```bash
quarto render usgc-invoice.qmd  
```

Each command produces a PDF (and intermediate `.tex`/`.ipynb` artifacts). Delete any generated files with `quarto clean` if needed.

## Customizing invoices

1. Edit `invoice-data.json` for new company, invoice, and billing details.
3. Re-render `usgc-invoice.qmd`.

Because the layout lives in one place, LaTeX tweaks in the `include-in-header` block immediately apply to every invoice.

## License

This project preserves the original BSD 3-Clause license from U.S. Graphics Company. See [`LICENSE`](LICENSE) for details.
