# Derek Bixler: academic website

A Quarto website. Each page is one plain-text file.

| To change | Edit |
|---|---|
| Home page | `index.qmd` |
| Research, Teaching, CV pages | `research.qmd`, `teaching.qmd`, `cv.qmd` |
| Menu, footer, site description | `_quarto.yml` |
| Colors | the four color values at the top of `theme/site.scss` |
| Photo | replace `images/portrait.jpg` with a new picture of the same name (a 4:5 portrait crop fits best) |
| CV download | replace `files/Bixler_CV.pdf` with your new PDF, keeping the same file name |
| How faded the drawings are | the `opacity` number near the start of `images/capitol.svg` and `images/archive.svg` (1 is solid) |

## Adding an entry

Dated entries are a date, then a line that starts with a colon and three spaces:

    2027
    :   "Paper title." Conference or journal name.

Entries on the home page's research list look like this:

    - ["Paper title"]{.entry} [Under review]{.status}

## Seeing it on your computer

Install Quarto from <https://quarto.org>, open a terminal in this folder, and run `quarto preview`.
RStudio users can open the folder and click Render.

## Publishing on GitHub Pages

1. On GitHub, create a public repository named `YOUR-USERNAME.github.io`.
2. Put everything in this folder into it, including the hidden `.github` folder, on the `main` branch.
3. In the repository, go to Settings, then Pages, and set Source to "GitHub Actions".
4. In `_quarto.yml`, fill in `site-url` with `https://YOUR-USERNAME.github.io` and remove the `#`.

GitHub then builds the site each time you change a file. The Actions tab shows progress.
You do not need Quarto on your own computer for this.

## Credits

Typefaces: Besley and Old Standard TT, both under the SIL Open Font License.
The Capitol and archive drawings are original to this site.
