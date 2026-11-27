<h1 align="center">Starflix</h1>

<p align="center">
  <strong>Browse movies, TV series and the people behind them, powered by The Movie Database (TMDB) API.</strong>
</p>

<p align="center">
  <a href="https://starflix-mu.vercel.app/"><strong>Live demo: starflix-mu.vercel.app</strong></a>
</p>

<p align="center">
  <img alt="React 17" src="https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=white">
  <img alt="Create React App 5" src="https://img.shields.io/badge/Create%20React%20App-5-09D3AC?logo=createreactapp&logoColor=white">
  <img alt="React Router 6" src="https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white">
  <img alt="MUI 5" src="https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white">
  <img alt="Sass" src="https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white">
  <img alt="TMDB API" src="https://img.shields.io/badge/API-TMDB-01B4E4?logo=themoviedatabase&logoColor=white">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg">
</p>

![Starflix home page](docs/screenshot.png)

## Features

- **Home page** with popular movies, popular series and popular people.
- **Movies**: most popular, top rated, upcoming and now playing lists.
- **Series**: most popular, top rated, on the air and airing today lists.
- **People**: popular people in film and TV.
- **Search** for movies, series or people from their own pages.
- **"Show more" pagination** that loads the next page of results into each list.
- **Movie and series detail pages** with cast and crew, similar titles and user reviews.
- **Person detail pages** with the movies and series that person has appeared in.
- **Adult content indicator** on titles, based on TMDB's `adult` flag.
- **Cancelled requests**: in-flight API calls are aborted with `AbortController` when you leave a page.

## Tech stack

| Area | Tools |
| --- | --- |
| UI | [React 17](https://react.dev/) |
| Tooling | [Create React App 5](https://create-react-app.dev/) (`react-scripts`) |
| Routing | [React Router 6](https://reactrouter.com/) |
| Components and icons | [MUI](https://mui.com/) (`@mui/material`, `@mui/icons-material`) |
| Styling | [Sass](https://sass-lang.com/) (SCSS) |
| Data | [TMDB API v3](https://developer.themoviedb.org/) over the native `fetch` API |

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 14 or newer (required by Create React App 5) and npm
- A free TMDB API key

### 1. Get a TMDB API key

1. Create a free account at [themoviedb.org](https://www.themoviedb.org/signup).
2. Go to **Settings > API** ([themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)) and request an API key.
3. Copy the **API Key** (the v3 auth key, not the Read Access Token).

### 2. Clone and install

```bash
git clone https://github.com/bl4tcz/Starflix.git
cd Starflix
npm install
```

### 3. Add your API key

The app does not read environment variables. The key is set in [`src/services/config.js`](src/services/config.js):

```js
export const BASE_URL = 'https://api.themoviedb.org/3/';
export const API_KEY = '?api_key=YOUR_TMDB_API_KEY';
```

Replace `YOUR_TMDB_API_KEY` with your own key and keep the `?api_key=` prefix, because the services append it straight onto each request URL.

### 4. Run it

```bash
npm start
```

The app opens at [http://localhost:3000](http://localhost:3000).

### Available scripts

| Command | What it does |
| --- | --- |
| `npm start` | Starts the development server |
| `npm run build` | Builds an optimized production bundle into `build/` |
| `npm test` | Runs the test runner in watch mode |
| `npm run eject` | Ejects from Create React App (one-way operation) |

## Project structure

```
src/
├── App.js             # Route definitions
├── components/        # Reusable UI: navbar, footer, lists, sections, search bar, reviews...
├── global/            # Global SCSS styles and variables
├── hooks/             # Custom hooks (global loading screen)
├── routes/            # Route names and paths used by the navigation
├── services/          # TMDB API calls: movies, series, people + config.js
└── views/             # Pages: home, movies, series, people and detail pages
```

Imports are absolute from `src/` (configured in `jsconfig.json`), for example `import Navbar from "components/navbar"`.

## Credits

<a href="https://www.themoviedb.org/"><img src="src/components/footer/components/assets/TheMovieDataBaseLogo.svg" alt="The Movie Database (TMDB) logo" height="20"></a>

Movie, series and people data, images and reviews come from [The Movie Database (TMDB)](https://www.themoviedb.org/).

This product uses the TMDB API but is not endorsed or certified by TMDB.

## License

Released under the [MIT License](LICENSE).

## Author

**Bryant Caballero**: [dev.criollolabs.com](https://dev.criollolabs.com) · [GitHub](https://github.com/bl4tcz)

---

<p align="center">If you like Starflix, consider giving the repo a star. It helps others find it.</p>
