# Deploying on GitHub Pages

The dashboard is static, so GitHub Pages can host it directly.

1. Push the repository to GitHub (it must contain `index.html` and
   `spec_conf_lens_db.csv` in the same folder).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the
   `main` branch and the `/ (root)` folder, and save.
4. After a minute the page is live at
   `https://<owner>.github.io/<repository>/`.

Updating the page is then just a commit: edit `spec_conf_lens_db.csv` or
`index.html` and push.

The page's links point at the AGEL Survey website, an ADS library and a
companion redshift page on GitHub Pages. Edit the Links panel in `index.html`
if you host a copy elsewhere.
