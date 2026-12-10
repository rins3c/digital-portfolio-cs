# Eldrin David Asuncion — Cybersecurity Portfolio

A dark, terminal-inspired personal portfolio website focused on cybersecurity roles,
hosted on GitHub Pages.

## Folder Structure

```
digital-portfolio/
├── index.html          ← The whole site: all content and all styles (inline <style>)
├── Resume.pdf          ← Linked from the Download Resume button
├── README.md           ← This file
└── assets/
    └── headshot.jpg    ← Hero photo (optional; hidden if missing)
```

## How to Use

### Open Locally
Just double-click `index.html` — no server, no install needed.

### Update Your Content
All content lives in `index.html`: hero, skills, projects, labs, experience,
education and certifications are written directly in the HTML. Edit the
matching section there to update it.

### Profile Photo
Save a square photo as `assets/headshot.jpg`. It shows as a circle above the
name in the hero, and is hidden automatically if the file is missing.

### Update the Resume
Replace `Resume.pdf` in the repo root, keeping the same file name.

## Deploy

GitHub Pages: Settings → Pages → Deploy from `main` (root).

## Customize the Theme

All colours are CSS variables at the top of the `<style>` block in `index.html`:

```css
:root {
  --accent:  #00e5a0;   /* primary green */
  --accent2: #0077ff;   /* blue card borders */
  --bg:      #0a0d0f;   /* darkest background */
}
```
