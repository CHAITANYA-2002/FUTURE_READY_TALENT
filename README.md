<div align="center">

<img src="docs/screenshots/home-light.jpg" alt="Techie Pedia home page" width="880">

# Techie Pedia

**A responsive multi-page technology blog, built and shipped to Azure Static Web Apps through a GitHub Actions pipeline.**

Built during the **Microsoft Future Ready Talent** virtual internship.

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)
![Azure Static Web Apps](https://img.shields.io/badge/Azure_Static_Web_Apps-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Responsive](https://img.shields.io/badge/responsive-414px_→_1440px-success?style=flat-square)

</div>

---

## About

**Future Ready Talent** is a Microsoft-backed virtual internship run with Azure, focused on shipping a real project onto Azure cloud services rather than just building one locally.

Techie Pedia is that project: a three-page technology blog with a light/dark theme, a hero carousel, video lightboxes and a fully responsive layout — wired to **Azure Static Web Apps** so every push to `master` triggers an automated build and deploy.

| | |
|---|---|
| **Program** | Microsoft Future Ready Talent |
| **Type** | Static multi-page website |
| **Pages** | Home · About · Contact |
| **Hosting** | Azure Static Web Apps |
| **CI/CD** | GitHub Actions (`Azure/static-web-apps-deploy@v1`) |
| **Assets** | 83 images · 15 webfont files · 2,047 lines of HTML |

---

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/screenshots/home-light.jpg" alt="Home page, light theme"><p align="center"><sub><b>Home — light</b></sub></p></td>
<td width="50%"><img src="docs/screenshots/home-dark.jpg" alt="Home page, dark theme"><p align="center"><sub><b>Home — dark</b></sub></p></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/about.jpg" alt="About page"><p align="center"><sub><b>About</b></sub></p></td>
<td width="50%"><img src="docs/screenshots/contact.jpg" alt="Contact page"><p align="center"><sub><b>Contact</b></sub></p></td>
</tr>
</table>

<div align="center">
<img src="docs/screenshots/home-mobile.jpg" alt="Mobile, light theme" width="270">
&nbsp;&nbsp;&nbsp;
<img src="docs/screenshots/home-mobile-dark.jpg" alt="Mobile, dark theme" width="270">
<p><sub><b>414 px viewport — light and dark</b></sub></p>
</div>

<details>
<summary><b>Full home page</b></summary>
<br>
<img src="docs/screenshots/home-full.jpg" alt="Full home page">
</details>

---

## Features

| Feature | Implementation |
|---|---|
| **Light / dark theme** | `data-theme` attribute on `<html>`, persisted to `localStorage` so the choice survives a reload — [`assets/js/theme-change.js`](assets/js/theme-change.js) |
| **Hero carousel** | Owl Carousel, autoplay with responsive breakpoints |
| **Video lightbox** | Magnific Popup, opens inline without leaving the page |
| **Responsive layout** | Bootstrap grid, verified from 414 px through 1440 px |
| **Blog structure** | Featured posts, category cards, sidebar widgets, comment and like counts |
| **Scroll-to-top** | Appears on scroll, smooth-scrolls back |
| **Custom styling** | A single 21,628-line stylesheet driving both themes |

---

## Deployment

Every push to `master` runs [`.github/workflows/azure-static-web-apps-lemon-stone-08a65af10.yml`](.github/workflows/), which builds and uploads the site to Azure Static Web Apps. Pull requests get their own preview environment, torn down automatically when the PR closes.

```yaml
- name: Build And Deploy
  uses: Azure/static-web-apps-deploy@v1
  with:
    azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN_... }}
    action: "upload"
    app_location: "/"      # source at the repo root
    api_location: ""       # no serverless API
    output_location: ""    # no build step — static assets ship as-is
```

Because there is no build step, the deployment is a direct upload: no bundler, no `node_modules`, no build cache.

> **Note** — the original Azure Static Web Apps resource was provisioned on the free internship tier and has since been deprovisioned, so the old URL no longer resolves. The workflow is intact and will deploy again as soon as it is pointed at a new resource and given an `AZURE_STATIC_WEB_APPS_API_TOKEN` secret.

---

## Run locally

No build step and no dependencies — open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
```

```bash
npx serve .
```

Then visit `http://localhost:8000`.

---

## Project structure

```text
FUTURE_READY_TALENT/
├── index.html                  # home — carousel, featured posts, category grid
├── about.html                  # about — team, stats, testimonials
├── contact.html                # contact — form, map, details
├── assets/
│   ├── css/style-starter.css   # all styling, both themes
│   ├── js/
│   │   ├── theme-change.js     # light/dark toggle + localStorage
│   │   ├── owl.carousel.js     # hero carousel
│   │   ├── jquery.magnific-popup.min.js
│   │   ├── bootstrap.min.js
│   │   └── counter.js          # animated statistics
│   ├── images/                 # 83 images
│   └── webfonts/               # Font Awesome
├── .github/workflows/          # Azure Static Web Apps CI/CD
└── docs/screenshots/           # the images in this README
```

---

## Credits

The visual template is **[Techie Pedia by W3Layouts](https://w3layouts.com/)**, used under their free-template licence. The work in this repository is the customisation, the theme behaviour, the asset organisation, and the Azure Static Web Apps deployment pipeline built on top of it.

Libraries: [Bootstrap](https://getbootstrap.com/) · [jQuery](https://jquery.com/) · [Owl Carousel](https://owlcarousel2.github.io/OwlCarousel2/) · [Magnific Popup](https://dimsemenov.com/plugins/magnific-popup/) · [Font Awesome](https://fontawesome.com/)

Blog copy is placeholder text — this is a front-end and deployment exercise, not a content site.
