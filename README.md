# Techie Pedia

Static technology blog created for the Future Ready Talent program. The site presents a responsive blog-style experience with featured posts, category sections, theme switching, video popup behavior, and Azure Static Web Apps deployment workflow practice.

## Highlights

- Multi-page static website with home, about, and contact pages.
- Responsive blog layout with hero carousel, article cards, sidebar content, and image sections.
- Light/dark theme toggle.
- Video popup and scroll-to-top interactions.
- Azure Static Web Apps workflow under `.github/workflows/`.

## Tech Stack

| Area | Tools |
|---|---|
| Structure | HTML |
| Styling | CSS, Bootstrap |
| Interaction | JavaScript, jQuery |
| UI Libraries | Owl Carousel, Magnific Popup, Font Awesome |
| Deployment | Azure Static Web Apps, GitHub Actions |

## Repository Structure

```text
FUTURE_READY_TALENT/
|-- assets/
|   |-- css/
|   |-- images/
|   |-- js/
|   |-- webfonts/
|-- index.html
|-- about.html
|-- contact.html
|-- .github/workflows/
```

## Run Locally

Because this is a static site, you can open `index.html` directly in a browser.

For a local server:

```bash
npx serve .
```

## Deployment Notes

The project is structured for Azure Static Web Apps:

- App location: `/`
- Output location: `/`
- API location: leave empty

The GitHub Actions workflow can deploy the site when connected to an Azure Static Web Apps resource.

## Portfolio Value

This project demonstrates responsive frontend development, static asset organization, UI interactions, and introductory cloud deployment workflow experience.
