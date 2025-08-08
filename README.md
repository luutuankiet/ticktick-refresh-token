# ticktick-refresh-token
A simple site for developers to easily get their own refresh token for TickTick's API.

# How to run

Clone the repo

	yarn

	yarn run dev


#### :star: Please give this repo a star/share if it helps you at all!

### Motive
This project was originally created to simplify obtaining Spotify API refresh tokens. It has been repurposed to serve the same function for the TickTick API. The core idea remains: provide a straightforward way to get refresh tokens without complex manual authorization flows.

# How to deploy to GH pages

change the homepage to your github pages url in package.json

change the 'base' in vite.config.js to your github repo name

	yarn run gh-pages-deploy
