# ELIGA website (static preview)

Single-page-app preview of the ELIGA Innovative Services site. Plain HTML, CSS and JavaScript: no build step.

## Run locally
Open `index.html` in a browser, or serve the folder:
    python3 -m http.server 8080

## Structure
    index.html            all pages, styles and scripts (hash routes: #home #company #capabilities #industries #projects #contact)
    assets/images/        photographs and video posters
    assets/video/         muted, looping page videos
    .htaccess             cache rules for GoDaddy cPanel

## Deploy (GoDaddy cPanel)
Upload the contents of this folder to `public_html`.

## Notes
- Fonts (Inter, Plus Jakarta Sans, Instrument Serif) load from Google Fonts.
- The contact form is preview-only; it does not send anything yet.
- This is the design preview, not the React + Vite project. Porting it into the Lovable export is a separate step.
