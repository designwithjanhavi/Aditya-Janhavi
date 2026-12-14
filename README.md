# Wedding invitation and RSVP

A single-page, mobile-first invitation. Everything (images, fonts, song) is inside `index.html`.

## Push to GitHub

```bash
cd wedding-invite
git init
git add .
git commit -m "Add wedding invitation"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Put it online with GitHub Pages

Repo > Settings > Pages > Source: "Deploy from a branch" > Branch: `main`, folder `/ (root)` > Save.
The site appears at `https://<your-username>.github.io/<your-repo>/`.

## Notes

- RSVPs go to the WhatsApp number set in `index.html` (search for `const C={wa:`).
- Guests' phones play sound only after a first tap; this is a browser rule.
