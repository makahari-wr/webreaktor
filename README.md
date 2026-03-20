# WebReaktor

Website voor [webreaktor.nl](https://www.webreaktor.nl), gebouwd met [Hugo](https://gohugo.io/).

## Vereisten

- [Hugo](https://gohugo.io/installation/) (extended edition)
- [Node.js](https://nodejs.org/) (voor Gulp en PurgeCSS)

## Installatie

```bash
npm install
```

## Development

Start de Hugo development server:

```bash
hugo server
```

## Build

De volledige build-pipeline:

```bash
# 1. Optimaliseer afbeeldingen
npx gulp images

# 2. Bundel en minify JavaScript
npx gulp bundleAndMinifyJs

# 3. Bouw de site
hugo

# 4. Verwijder ongebruikte CSS
purgecss --config purgecss.config.js

# 5. Hernoem public naar httpdocs
mv public httpdocs
```

## Projectstructuur

```
webreaktor/
├── archetypes/       # Hugo content templates
├── assets/           # SCSS en andere assets (Hugo Pipes)
├── content/          # Pagina's en blogposts
├── layouts/          # Hugo templates
├── static/           # Statische bestanden (JS, CSS, afbeeldingen)
├── themes/           # Hugo thema
├── gulpfile.js       # Gulp taken (images, JS bundling)
├── hugo.toml         # Hugo configuratie
├── purgecss.config.js # PurgeCSS configuratie
└── package.json      # Node.js dependencies
```
