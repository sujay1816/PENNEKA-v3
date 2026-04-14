# Peneka — Mythology on Fabric

A showcase website for **Peneka**, a t-shirt brand inspired by Indian mythology characters.

## Tech Stack

- Pure HTML / CSS / JavaScript (no framework dependency)
- Deployed as a static site on **Vercel**

## Local Development

```bash
npx serve public
```

Then open [http://localhost:3000](http://localhost:3000).

## Deploy to Vercel

### Option 1 — Vercel CLI

```bash
npm i -g vercel
vercel
```

### Option 2 — GitHub Integration

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the repository
4. Vercel auto-detects the config — just click **Deploy**

### Option 3 — Drag & Drop

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the `public/` folder into the upload area

## Project Structure

```
peneka-website/
├── public/
│   └── index.html      # Full site (HTML + CSS + JS in one file)
├── vercel.json          # Vercel deployment config
├── package.json
├── .gitignore
└── README.md
```

## Customisation

All product data, colours, and content can be edited directly in `public/index.html`:

- **Products** — Edit the `products` array in the `<script>` block
- **Colours** — Update CSS variables in `:root`
- **Contact info** — Edit the contact section HTML
