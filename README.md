# Micron Brochure Landing Page

A mobile-first brochure landing page for Micron / Lithotech Food & Spice
Machinery. Visitors complete the embedded Google Form, then follow the
confirmation link to view or download the product catalogue.

## Included

- Branded landing page with embedded Google Form
- Dedicated brochure viewer and PDF download page
- Micron logo and social-preview artwork
- `fine-catalog.pdf`
- Render Blueprint configuration
- No database, server, environment variables, or build dependencies

## Deploy to Render

### Option 1: Render Blueprint

1. Push this repository to GitHub.
2. In Render, select **New > Blueprint**.
3. Connect the GitHub repository.
4. Render will read `render.yaml` and create a public static site.

### Option 2: Render Static Site

1. In Render, select **New > Static Site**.
2. Connect the GitHub repository.
3. Use `echo "Static site ready"` as the build command.
4. Use `public` as the publish directory.

Render supports static sites through `type: web`, `runtime: static`, and
`staticPublishPath` in a Blueprint:
https://render.com/docs/blueprint-spec

## Required after the first Render deployment

Render will assign a URL similar to:

`https://micron-brochure.onrender.com`

Update the Google Form confirmation message so it contains:

`https://YOUR-RENDER-URL.onrender.com/brochure/`

Suggested confirmation message:

> Thank you for submitting your details. Click the link below to view or
> download the Micron product catalogue:
> https://YOUR-RENDER-URL.onrender.com/brochure/

Generate the final QR code only after the permanent Render or company-domain
URL is confirmed. The QR should point to the site root:

`https://YOUR-RENDER-URL.onrender.com/`

## GitHub upload

Create an empty GitHub repository, then run:

```bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

The Google Form and response Sheet remain managed by Google; Render only hosts
the landing page and brochure PDF.
