# Visionary Labs UI

Visionary Labs is a responsive creative agency concept with separate desktop and mobile layouts.

Created as a Syntecxhub UI/UX design project.

[Live showcase](https://abdurrah0006.github.io/visionary-labs-ui/) · [Case study](https://abdurrah0006.github.io/#/projects/visionary-labs-ui)

![Visionary Labs UI preview](screenshots/cover.webp)

## What it does

The layout gives each service and project room to stand on its own, then leads visitors toward an enquiry.

- Desktop and mobile layouts
- Agency services
- Project work
- Reusable components

## Technology

`Figma` · `Auto Layout` · `Components`

I used Auto Layout and shared Figma components to keep spacing, type and controls aligned across both versions.

## Run locally

From the repository root, serve the site with Python 3.

```sh
python -m http.server 5500 --directory "showcase"
```

Open [localhost:5500](http://localhost:5500/) in a browser.

Open the original Figma file in Figma to inspect the design. The [presentation PDF](Visionary%20Labs.pdf) and exported screens are available in the repository. The web gallery displays the design and does not process real transactions.

## Implementation notes

A wide composition can make the sequence of content ambiguous when it collapses. I checked which heading and action should appear first on a phone.

I learned to treat mobile reading order as its own design decision.

## More screenshots

![Visionary Labs UI view 2](screenshots/view-1.webp)

![Visionary Labs UI view 3](screenshots/view-2.webp)

## Deployment

The Pages workflow publishes from `main`. [View the workflow](.github/workflows/pages.yml).
