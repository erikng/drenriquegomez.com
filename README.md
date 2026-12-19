# [drenriquegomez.com](https://drenriquegomez.com/)

## Local development

Use the Node version in `.nvmrc` and the npm version listed under `packageManager` in `package.json`.
Run `npm ci` and `npm run dev` to start Astro. To test a production build, run
`npm run build` followed by `npm run preview`.

## Publishing

GitHub Actions builds pull requests against `web`. A push to `web` or a manual run
on that branch publishes `dist/` to GitHub Pages. The domain is in `public/CNAME`.

Check the `css-select` and `css-what` overrides for SVGO when updating Astro.
The fonts and their licenses are in `public/fonts/`.

Both the home page and the 404 page show the Houston memorial and the office
closure in English and Spanish. A visitor who follows the old
/lawoffice/contact.php link will see the closure on the 404 page.
