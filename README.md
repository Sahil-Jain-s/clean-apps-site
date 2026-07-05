# CleanApps Legal

Static GitHub Pages site for CleanApps legal pages.

## Pages

- `sudoku-privacy-policy.html`: Privacy policy for Clean Sudoku.

## GitHub Pages Setup

1. Create a public GitHub repository named `cleanapps-legal`.
2. Push this repository to `main`.
3. In GitHub, go to repository Settings -> Pages.
4. Set Source to `Deploy from a branch`.
5. Set Branch to `main` and folder to `/root`.
6. Confirm the custom domain is `privacy.cleanapps.dev`.
7. Enable `Enforce HTTPS` once GitHub allows it.

## DNS

Create this DNS record at the domain provider:

```text
Type: CNAME
Name/Host: privacy
Value/Target: YOUR_GITHUB_USERNAME.github.io
```

Use this Play Console privacy policy URL:

```text
https://privacy.cleanapps.dev/sudoku-privacy-policy.html
```
