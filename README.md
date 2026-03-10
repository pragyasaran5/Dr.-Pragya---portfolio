# Portfolio Site

This folder contains a static portfolio website for Dr. Pragya Saran.

## Main files

- `index.html` for the homepage
- `styles.css` for all shared styling
- `script.js` for the mobile menu and reveal animation
- `articles/` for the sample and published article pages
- `assets/pragya-profile.jpg` for the profile image

## Open locally

Open `index.html` in any browser.

## Deploy

### GitHub Pages

- Push this workspace to a GitHub repository
- Keep the workflow at `.github/workflows/deploy-portfolio.yml`
- In GitHub, set Pages to use `GitHub Actions`
- The workflow will publish the `portfolio-site` folder

### Netlify

- Keep `netlify.toml` in the workspace root
- Connect the repository to Netlify or drag the `portfolio-site` folder into Netlify
- Netlify will publish the static site directly
