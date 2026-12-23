# Aryan Jain

[View my portfolio](https://ari-j3104.github.io/portfolio-Ari-J3104.github.io/)

This is a static GitHub Pages website. Open `index.html` in a browser to preview the site locally. All site paths are relative, so the same files work in a project subdirectory.

## Editing the site

| File | What to change |
| --- | --- |
| `index.html` | Intro, featured projects, longer bio and photos |
| `projects.html` | Project descriptions, results, links and research papers |
| `resume.html` | The web version of my experience, education and skills |
| `pdfs/resume.pdf` | The résumé linked from the Open PDF and Download résumé buttons |
| `css/styles.css` | Page layout, typography, colors and mobile styles |
| `assets/` | Charts, initials and locally hosted fonts |
| `img/` | Portrait, HackBU photo and campus gallery |

To make a text change, open the HTML file on GitHub, select the pencil icon, edit the text and commit the change. Update the corresponding homepage summary when changing a featured project. Keep the project section IDs in sync with the links in `index.html`.

To replace the downloadable résumé, upload a file named `resume.pdf` into `pdfs/`. Update the text in `resume.html` separately. Check that the contact details are intended for public viewing.

## Publishing on GitHub Pages

The homepage belongs at the top level of the repository. If using branch publishing, choose **Settings → Pages → Deploy from a branch**, then **main** and **/(root)**. Monitor the deployment in **Actions**. The site has no build dependencies.

## Sources

- Portfolio chart — median forecasts and 90% intervals from Tables 2 and 3 of the [capstone paper](pdfs/portfolio-risk.pdf).
- Steam chart — six- and twelve-month launch retention errors from [Steam Game Intelligence](https://github.com/Ari-J3104/steam-game-intelligence). Light bars show persistence and dark bars show the model.
- Volatility chart — monthly averages of available daily closes for Cboe VIX from January 2000 through December 2025, via [FRED series VIXCLS](https://fred.stlouisfed.org/series/VIXCLS). See the [credit spread analysis](pdfs/credit-spreads.pdf).
- DM Sans is included under the [SIL Open Font License](assets/OFL.txt).
