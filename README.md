# Writeoff — website

Marketing, support and privacy pages for **Writeoff**, an expense and receipt
tracker for iPhone that gets your records ready for tax time. Served by GitHub
Pages.

| Page | URL |
|---|---|
| Marketing | <https://z1order.github.io/writeoff-site/> |
| Support | <https://z1order.github.io/writeoff-site/support/> |
| Privacy policy | <https://z1order.github.io/writeoff-site/privacy/> |

The first two are what App Store Connect asks for as the marketing URL and
support URL; the privacy policy URL is required for every app, even one that
collects nothing. **These pages have to be live before the app is submitted** —
a reviewer opening a 404 is a Guideline 1.5 rejection.

Plain HTML and one stylesheet — no build step. Edit and push, and Pages
redeploys. `.nojekyll` stops GitHub running the files through Jekyll.

The screenshots are the same ones taken for the App Store listing, from
`Writeoff/AppStore/screenshots/`, on an iPhone 17 Pro Max simulator with the
status bar overridden to 9:41.

Unlike the other apps in this account, Writeoff genuinely uses two device
capabilities — the camera and photo picker for receipts, and local notifications
for the evening reminder — so the privacy policy describes both rather than
claiming the app touches nothing. Keep it in step with the app if either changes.

This repository contains only the website. The app source lives elsewhere, in a
private repository.
