# Nkosana Mhlanga site (static, for Render)

## Files
- index.html: the whole site
- render.yaml: tells Render to serve it as a static site

## Deploy on Render
1. Create a new GitHub repo and upload these files to it
2. In Render, click New, then Blueprint, and pick the repo (it reads render.yaml)
   - Or: New, Static Site, pick the repo, leave Build Command empty, set Publish Directory to `.`
3. Click Deploy. Render gives you a link ending in .onrender.com

## Before you share it
- Open index.html and find SETTINGS near the bottom
- Paste your Formspree form address into FORM_ENDPOINT, otherwise requests are not sent
- Update CLAIMED and the PAIRS editions as numbers go

## Custom domain
- In Render, open the site, go to Settings, then Custom Domains
