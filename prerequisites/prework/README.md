# Building the prework page

The prework page is based on the source document and spreadsheet in the parent `prerequisites` folder. The checker bundle is copied into `source/assets/downloads/` for the page download.

When publishing a new checker bundle, update both `prerequisites/prerequisites_check_latest.zip` and `source/assets/downloads/prerequisites_check_latest.zip` to point to the new version, and copy that version into `source/assets/downloads/` before rebuilding. MkDocs copies the linked ZIP into the HTML site.

Install MkDocs Material in a Python environment, then build from this directory:

```sh
python -m pip install mkdocs-material
mkdocs build --strict -f mkdocs.yml
```

The output is written directly to `../../docs/prework-html/PSOC_Devcon_EMEA27.html`. Keep the generated assets alongside the HTML file. The Markdown and its images are in `source/`. Add links to future documents manually in `../../docs/index.html`.
