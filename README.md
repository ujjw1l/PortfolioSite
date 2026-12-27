# Ujjwal Gupta — Portfolio

Personal portfolio site, live at https://ujjw1l.github.io/PortfolioSite/

Computer Science undergraduate at Chandigarh University (Class of 2028) focused on
Machine Learning and MLOps — building ML systems that ship, from data preprocessing
and model evaluation to FastAPI services and React frontends.

## What's here

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: hero, about, projects, skills, patent, certifications, resume, contact |
| `style.css` | All styling (dark slate + cyan, responsive, reduced-motion aware) |
| `script.js` | Mobile menu, active-nav highlighting, reveal-on-scroll, copy-email, back-to-top |
| `pic.jpg` | Portrait photo |
| `favicon.png` | Browser tab icon |
| `resume-preview.png` | Preview image of the resume |
| `Ujjwal_Gupta_resume.pdf` | One-page resume (downloadable from the site) |

Plain HTML, CSS and JavaScript — no build step. Open `index.html` in a browser,
or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Updating

- **Resume:** replace `Ujjwal_Gupta_resume.pdf` and `resume-preview.png` together,
  keeping the same filenames, and the site picks them up with no code changes.
- **Contact form:** submissions go through Formspree (form ID in the `action`
  attribute of the form in `index.html`).
- **Projects / skills / certifications:** edit the matching section in `index.html`;
  each section is commented.

## Links

- GitHub: https://github.com/ujjw1l
- LinkedIn: https://www.linkedin.com/in/ujjwalgupta20
- Email: ujj2110bwn@gmail.com

## License

MIT — see [LICENSE](LICENSE).
