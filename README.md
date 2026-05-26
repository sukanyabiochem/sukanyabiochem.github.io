# sukanyabiochem.github.io

Professional academic profile site for **Sukanya Konar, Ph.D.** — computational chemistry, CADD, and molecular dynamics.

Live site (after deployment): [https://sukanyabiochem.github.io](https://sukanyabiochem.github.io)

## Deploy to GitHub Pages

1. **Create the repository** on GitHub:
   - Go to [github.com/new](https://github.com/new)
   - Repository name: `sukanyabiochem.github.io` (must match your username exactly)
   - Set visibility to **Public**
   - Do not initialize with a README (this folder already has one)

2. **Push this folder** from your terminal:

```bash
cd "/Users/sukanyakonar/Desktop/Job_application/github_page/sukanyabiochem.github.io"
git add .
git commit -m "Add professional GitHub Pages profile site"
git remote add origin https://github.com/sukanyabiochem/sukanyabiochem.github.io.git
git branch -M main
git push -u origin main
```

3. **Enable GitHub Pages** (if not automatic):
   - Repository → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
   - Save

Your site should be live at **https://sukanyabiochem.github.io** within 1–2 minutes.

## Local preview

Open `index.html` in a browser, or run a simple server:

```bash
python3 -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

## Customize

- **Profile photo:** replace `assets/img/profile.jpg`
- **CV:** replace `assets/docs/Sukanya_Konar_CV.pdf`
- **Content:** edit `index.html` sections (highlights, publications, skills)
- **Styling:** edit `assets/css/style.css` (colors in `:root` variables)

## Structure

```
sukanyabiochem.github.io/
├── index.html
├── assets/
│   ├── css/style.css
│   ├── img/profile.jpg
│   └── docs/Sukanya_Konar_CV.pdf
└── README.md
```
