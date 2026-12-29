# Shreeyans Vichare — Portfolio (Classic)

![Website Preview](assets/images/preview.png)

This is my simple, classic portfolio website — live at [shreeyans2305.github.io/classic](https://shreeyans2305.github.io/classic/). I plan on adding a studio version in the future using React.

It was inspired by surfing the internet and discovering people in research positions (I love research and want to get into it in the future!) who had their own personal websites. It was really helpful to see their work and get a sense of what they are passionate about. I hope this website is helpful to you too!

---

## Built With

- [Jekyll](https://jekyllrb.com/) (GitHub Pages compatible)
- [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) remote theme
- Docker Compose (for local development)

---

## Running Locally

### 1. Clone the repository

git clone https://github.com/Shreeyans2305/classic.git
cd classic

### 2. Start the local server

#### Option 1: Using Docker

This repository includes a `docker-compose.yml` configured with Jekyll `4.2.2` and LiveReload:


docker compose up


Then open [http://localhost:4000/classic/](http://localhost:4000/classic/) in your browser.

To stop the server:

docker compose down

#### Option 2: Using Ruby & Bundler

If you have Ruby and Bundler installed locally:

bundle install
bundle exec jekyll serve --livereload

Then open [http://localhost:4000/classic/](http://localhost:4000/classic/) in your browser.

> **Note:** Jekyll automatically reloads content and layout edits, but any changes to `_config.yml` require restarting the server. I had to restart the container through docker a bunch of time, if you find out how I can use hot reload here, please let me know!

---

## Project Structure

- `index.md` — Main portfolio content
- `_config.yml` — Site metadata, theme, plugins, and author profile
- `_includes/head/custom.html` — Custom CSS overrides
- `_includes/masthead.html` — Navigation bar
- `assets/images/` — Images, including `preview.png`
- `docker-compose.yml` — Local Jekyll development environment


