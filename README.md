# shruti.karandikar.org

Plain HTML and CSS. No WordPress, database or build step.

- Edit text: open the matching `.html` file (`index.html` is the About page).
- Colors, fonts, spacing: `style.css`.
- Pictures: put them in `images/`. To change your portrait, replace `images/portrait.jpg`.
- To update your résumé: replace `resume.pdf`, keeping that exact name.

## Put it online with GitHub Pages (free)

1. Create a public GitHub repository named `Shruti-Karandikar.github.io` and upload the contents of this folder (not the folder itself).
2. Repository Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
3. Check the site at the github.io address GitHub shows you.
4. In the same Pages settings, set the custom domain to `shruti.karandikar.org`.
5. Where karandikar.org's DNS is managed, point `shruti` with a CNAME record to `shruti-karandikar.github.io`, replacing its current record.
6. Turn on "Enforce HTTPS" once GitHub offers it.

Before step 5, back up WordPress: Tools > Export > All content, and download `wp-content/uploads`.
Keep the old hosting until the new site works on your domain.
