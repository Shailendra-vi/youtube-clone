# YouTube Clone

A YouTube-style video browsing app built with React and the YouTube Data API v3. Browse a video feed, search, and open any video to watch it with its details and related videos.

## Features

- **Home feed** of videos from the YouTube Data API
- **Search** with a results page
- **Video page** with an embedded player (react-player), video details and more videos to watch
- Shared app state through React Context
- Material UI layout, deployed with Firebase Hosting through a GitHub Actions workflow

## Tech stack

React · React Router · Axios · Material UI · react-player · YouTube Data API v3 · Firebase Hosting

## Getting started

1. Create an API key with the **YouTube Data API v3** enabled in the Google Cloud Console.
2. Create a `.env` file (don't commit it):

```
REACT_APP_API_KEY=your_youtube_api_key
```

3. Run:

```bash
git clone https://github.com/Shailendra-vi/youtube-clone.git
cd youtube-clone
npm install
npm start   # http://localhost:3000
```
