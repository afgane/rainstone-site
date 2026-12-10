# Rainstone website

Source of <https://rainstone.anvilproject.org>, the landing page for
[Rainstone](https://github.com/afgane/rainstone), which reports the estimated
compute cost of Galaxy jobs, tools and workflow runs.

The site is static HTML and CSS with no build step. GitHub Pages serves the
`main` branch as is. To preview it locally:

```console
python3 -m http.server 8080
```

The font is Atkinson Hyperlegible, under the SIL Open Font License
(`fonts/OFL.txt`). Everything else is under the MIT License (`LICENSE`).
