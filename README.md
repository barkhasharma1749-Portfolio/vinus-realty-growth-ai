# Vinus Realty Growth AI

Assessment project: a mini website with strategy decks, research workflows, AI expert roles and Perplexity research for Vinus Consulting.

**Live site:** `https://YOUR-USERNAME.github.io/vinus-realty-growth-ai/`

## Folder structure

```
vinus-realty-growth-ai/
├── index.html      the website
├── README.md       this file
├── decks/          7 PowerPoint files
├── plugins/        Claude plugin zip
└── assets/         QR code images
```

## Publish on GitHub (no coding tools needed)

1. Sign in at github.com (create a free account if needed).
2. Click **+** (top right) > **New repository**.
3. Name it `vinus-realty-growth-ai`, set it to **Public**, click **Create repository**.
4. Click **uploading an existing file**.
5. Unzip the downloaded project, then drag in **everything inside the folder**: `index.html`, `README.md` and the `decks`, `plugins`, `assets` folders. Keep `index.html` at the top level.
6. Click **Commit changes**.
7. Go to **Settings > Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch **main**, Folder **/ (root)**, then **Save**.
8. Wait 1 to 2 minutes and refresh. Your site URL appears at the top of that page.

## Update the Perplexity link or QR code later

1. Open the Perplexity link in your browser and copy the address.
2. Create a QR image at any QR generator (for example qr-code-generator.com), download it as PNG.
3. In GitHub, open `assets/`, click **Add file > Upload files**, upload it with the same file name to replace the old one.
4. Open `index.html`, click the pencil icon, and replace the link inside `href="https://www.perplexity.ai/session/..."`, then commit.

## Make a QR code for the website itself

After the site is live, paste your GitHub Pages URL into a QR generator, download the PNG and add it to your README or slides.
