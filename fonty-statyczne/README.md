# Fonts of the static pages

Self-hosted copies of the Google Fonts files the hand-written pages in the repo root used to load from
fonts.googleapis.com (generator-ofert.html, sklep-palarnia.html, pod-lipami.html), downloaded on 2026-12-01.

- Only the `latin` and `latin-ext` files are kept; each page's `@font-face` rules keep Google's `unicode-range`
  values, so every character is drawn by the same file as before.
- The files are byte-identical to the ones Google serves (not subset, not renamed), so they are not a Modified
  Version under the SIL Open Font License and the Reserved Font Name "Plex" (IBM Plex) does not apply.
- `wght` in a file name: one variable file that serves every weight the page uses.
- Licences: `OFL-syne.txt`, `OFL-archivo.txt`, `OFL-ibmplexsans.txt`, `OFL-ibmplexmono.txt` (from github.com/google/fonts).

The folder `fonty/` next to this one is build output of the showcase projects; this folder is not.
