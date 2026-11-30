# Om Prathik Kaspa — Performance Marketer Portfolio

Official static portfolio showcasing Meta Ads case studies ($60K+ managed spend across 10+ AU & IN accounts), Elementor CRO landing page systems, server-side GTM Pixel & CAPI tracking, and diagnostic workflows.

## Structure & Live Routes

| Route | File | Description |
|---|---|---|
| `/` | `index.html` | **Main Portfolio (Editorial Red & Cream Archival)** |
| `/orange` or `/orange-version` | `orange-version.html` | **Secondary Edition (Orange & Charcoal Bento)** |
| `/deck` | `deck.html` | Slide Deck Edition |
| `/notion` | `notion.html` | Minimal Documentation Edition |
| `/assets/Om-Prathik-Kaspa-Resume.pdf` | `assets/Om-Prathik-Kaspa-Resume.pdf` | Downloadable Resume PDF |

## Updating Your Resume or Portrait Photo

- **Replace Resume PDF:** Drop your updated resume PDF at `assets/Om-Prathik-Kaspa-Resume.pdf` (keeping the exact filename), then commit and push to `main`.
- **Add Portrait Photo:** Replace the `.polaroid-monogram` placeholder inside `#about .polaroid-inner` in `index.html` with `<img src="assets/your-photo.jpg" alt="Om Prathik Kaspa" class="polaroid-photo">`.

## Deployment

Connected to Vercel via GitHub — every push to `main` automatically triggers a production deployment.
