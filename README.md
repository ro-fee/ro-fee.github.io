# ro-fee.github.io

My personal homepage hosted on GitHub Pages.

## About

This is a responsive single-page personal website built with HTML, CSS, and vanilla JavaScript. It features:

- Hero section with typewriter animation
- About me section with status cards
- Skills showcase with categorized icons
- GitHub stats cards (dynamic)
- Project showcase (fetched from GitHub API)
- Experience timeline
- Dark/light theme toggle
- Particle background animation
- Scroll reveal animations
- Fully responsive design

## How to Deploy

1. **Create a GitHub repository** named exactly: `ro-fee.github.io`
   - Replace `ro-fee` with your actual GitHub username
   - Must be **public** (or Pro account for private)

2. **Push this project** to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: personal homepage"
   git branch -M main
   git remote add origin https://github.com/ro-fee/ro-fee.github.io.git
   git push -u origin main
   ```

3. **Wait 1-2 minutes** for GitHub Pages to deploy automatically.

4. **Visit** `https://ro-fee.github.io` to see your page!

## How to Customize

1. Replace all `ro-fee` with your GitHub username
2. Replace `your-email@example.com` with your real email
3. Update the "About Me" text in `index.html`
4. Update the skills list to match your actual skills
5. Update the timeline entries with your real experience
6. Update social media links in the footer
7. Replace `/ro-fee.png` with your real avatar URL (or use `https://github.com/ro-fee.png`)

## Local Preview

Just open `index.html` in your browser — no server needed!

```bash
# On macOS
open index.html

# On Windows
start index.html

# On Linux
xdg-open index.html
```

## Tech Stack

- HTML5
- CSS3 (Custom properties, Grid, Flexbox, Animations)
- Vanilla JavaScript (ES6+)
- Font Awesome 6 (icons)
- GitHub REST API (projects data)
- GitHub Readme Stats (stats cards)

## License

MIT — feel free to use and modify!
