# Tigray Tours — static site (HTML + CSS)

This simple 5‑page static site scaffold (HTML + CSS) is set up to use images you place in the `assets/` folder.

Pages included:
- index.html — home / hero / featured tours
- about.html — background on Tigray
- tours.html — tour offers
- gallery.html — examples (references photo1..photo6)
- contact.html — contact form (static)

How to use
1. Put your photos into the `assets/` folder at the project root. Example filenames currently used (you already added these):
   - "abreha atsbeha.webp"
   - "gerealta.jpg"
   - "obelisk-kingdom-Aksum-Ethiopian-name-city.webp"
   - "yeha.jpg"
   - (Optional: hero.jpg, about-hero.jpg, and icons like `icon-heritage.png`, `icon-mountains.png`, `icon-culture.png`)
2. Open `index.html` in your browser (double-click) or use a small static server for a better experience:

   Example using Python 3 (in PowerShell):

   ```powershell
   cd 'c:\Users\danayk\OneDrive\Desktop\kidus'
   python -m http.server 8080; # then visit http://localhost:8080
   ```

Notes
-- If images are missing the site will show a blank/empty area; add images to `assets/` so the gallery and pages display correctly.
- Edit any HTML to change which filenames are referenced — the site doesn't depend on a backend.

Notes about filename spaces and web servers
- Filenames with spaces (e.g. "abreha atsbeha.webp") will work locally when opening files, but on some web servers they should be URL encoded or renamed (best practice: replace spaces with dashes or underscores).


If you'd like, I can also:
- Add a build script / live-reload server
- Convert the layout to use a small template engine
- Add sample images so you can preview right away
