# CliGenAILab & Cong Liu — Website

Static site served by GitHub Pages at **https://cligenailab.org/** (see `CNAME`).

| Page | URL | Source |
| --- | --- | --- |
| Lab home (news, team, projects, publications) | https://cligenailab.org/ | `index.html` |
| Cong Liu — personal page | https://cligenailab.org/personal/ | `personal/index.html` |
| Curriculum vitae | https://cligenailab.org/personal/cv.html | `personal/cv.html` |
| Academic life | https://cligenailab.org/personal/academic_life.html | `personal/academic_life.html` |
| AI manifesto | https://cligenailab.org/personal/ai_manifesto.html | `personal/ai_manifesto.html` |

## Layout

- `assets/css/site.css` — shared styles (Harvard crimson `#a51c30` + Boston Children's blue `#164989`).
- `assets/img/` — Harvard shield and Boston Children's Hospital logos.

## Updating

- **Lab news:** add a new `<li>` at the top of the 2026 list in `index.html` (`#news`). Tags: `tag pub`, `tag talk`, `tag team`, or plain `tag`.
  Add `class="highlight"` to the `<li>` to give it a filled crimson dot.
- **Lab members:** edit the `#team` section in `index.html`.
- **CV:** plain HTML in `personal/cv.html`; publications are grouped by year, newest first.
