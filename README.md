# ahsa-meat-privacy

Google Play policy pages for the Android app **مصادر لحوم مطاعم الأحساء / Al-Ahsa Meat Sources**, served as a static GitHub Pages site from the `main` branch.

## Live pages

| Page | File | Live URL |
| --- | --- | --- |
| Privacy policy (Arabic + English) | [`index.html`](index.html) | https://dark-mind.github.io/ahsa-meat-privacy/ |
| Delete your data (Arabic + English) | [`delete/index.html`](delete/index.html) | https://dark-mind.github.io/ahsa-meat-privacy/delete/ |

These are the URLs to give in the Play Console (App content → Privacy policy, and Data safety → Data deletion).

## Updating a page

Each page has the same text twice, an Arabic section (`<article id="ar">`) and an English section (`<article id="en">`), and each section has its own date line. When you change a page:

- [ ] Make the change in **both** the Arabic and the English section.
- [ ] Update the Arabic date line: `آخر تحديث: YYYY-MM-DD`
- [ ] Update the English date line: `Last updated: YYYY-MM-DD`
- [ ] Use the same date (format `YYYY-MM-DD`) in both lines.
- [ ] Only change the date on the page you edited; the privacy policy and the deletion page keep separate dates.
- [ ] Commit to `main` and wait a minute or two for GitHub Pages to publish.
- [ ] Open the live URL and check that both date lines show the new date.
- [ ] If the change affects what data the app collects or how it is deleted, update the Data safety form in the Play Console to match.

To find the date lines quickly:

```sh
grep -o -E "(آخر تحديث|Last updated): [0-9-]+" index.html delete/index.html
```
