# rafiquea03.github.io

Personal academic website of **Rafique Ahmed**, PhD student in Computer Vision & Colour Science at Northeastern University London.

Live at <https://rafiquea03.github.io>. Built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll template (MIT licence).

## Updating the site

| Section                                  | Edit                                                                           |
| ---------------------------------------- | ------------------------------------------------------------------------------ |
| About (bio, photo, interests)            | `_pages/about.md`, `assets/img/prof_pic.jpg`                                   |
| News                                     | add a file to `_news/` (copy an existing one)                                  |
| Publications                             | `_bibliography/papers.bib`; `selected = {true}` shows a paper on the home page |
| Projects                                 | `_projects/`                                                                   |
| Tools                                    | `_pages/tools.md`                                                              |
| Experience: teaching                     | `_teachings/`                                                                  |
| Experience: work, and the CV (web + PDF) | `_data/cv.yml`                                                                 |
| Social links                             | `_data/socials.yml`                                                            |
| Site settings                            | `_config.yml`                                                                  |

`assets/css/main.scss` is a local copy of the theme stylesheet with a few site overrides at the bottom (e.g. venue badge colours).

`words-to-hues/` is the standalone EACL 2027 project page linked from the paper. It is served as-is at `/words-to-hues/`, so keep that path.

## Publishing

Push to `main`. The **Deploy site** workflow builds the site and publishes it to the `gh-pages` branch, which GitHub Pages serves. When `_data/cv.yml` changes, the **Render a CV** workflow also regenerates `assets/rendercv/rendercv_output/Rafique_Ahmed_CV.pdf`.
