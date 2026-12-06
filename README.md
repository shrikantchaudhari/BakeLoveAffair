# BakeLoveAffair

The website for [bakeloveaffair.com](https://bakeloveaffair.com): theme cakes and cheesecakes, homemade in Berlin.

A plain static site. No build step, no dependencies. Open `index.html` or serve the folder:

```bash
python3 -m http.server 4322
```

## Editing

Everything you are likely to change is in `js/data.js`.

- **WhatsApp number**: not stored in the code. It is the repository secret `WHATSAPP_NUMBER` (Settings → Secrets and variables → Actions), digits only with country code, for example `4915112345678`. The publish workflow in `.github/workflows/deploy.yml` writes it into the live site. Locally the buttons open WhatsApp with the message filled in, but without a contact.
- **Add a cake**: put a photo in `assets/img/` (portrait, ideally 1080 px wide or more) and copy one of the blocks in `CAKES`. The `id` is the file name without `.jpg`.
- **Detail card text**: `desc` and `facts` of each cake are what visitors see when they tap a card.
- **Filters**: `CATEGORIES`. A filter chip only appears if at least one cake uses it.

## Rules

- No prices anywhere on the site.
- Ordering and contact happen through WhatsApp only.

## Files

- `index.html`: the page
- `css/style.css`: all styles
- `js/data.js`: content and settings
- `js/main.js`: animations and interactions
- `assets/`: photos and logo
