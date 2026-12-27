# Stellar Archives

Browse and filter Star Wars starships in an Angular 19 app. The app caches API responses to reduce repeat requests.

## Run locally

With Node.js 22 and npm installed, run these commands from the repository root.

```sh
npm ci
npm start
```

Open [localhost:4200](http://localhost:4200/).

## Screenshots

![Home Page](./public/home-page.png)

![Explore Page](./public/explore-page-with-filter.png)

## Tech stack

- Angular v19
- Angular Material 3
- flexboxgrid - [GitHub](https://github.com/kristoferjoseph/flexboxgrid)
- @ngneat/cashew (caching) - (reduce API calls & rate limit issues)

The theme in this app is a custom one created using `ng generate @angular/material:m3-theme`

### Theme colors

Primary: `#ffe300`
Secondary: `#cfc7a2`
Tertiary: `#a8d0b6`

Full list in `src/styles/_theme-colors.scss`
