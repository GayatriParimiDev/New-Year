<div align="center">
  <img src="assets/new-year-hero.png" alt="Gayatri celebrating New Year's Eve above a glowing pastel town with fireworks" width="100%">
  <h1>Gayatri's New Year's Eve Invitation</h1>
  <p>A playful, animated party invitation for welcoming the new year together.</p>
</div>

<p align="center">
  <img alt="Static HTML" src="https://img.shields.io/badge/site-static%20HTML%2FCSS%2FJS-9b83d4">
  <img alt="Theme" src="https://img.shields.io/badge/theme-midnight%20pastels-25203f">
  <img alt="RSVP" src="https://img.shields.io/badge/RSVP-Google%20Forms-8abfae">
</p>

## The idea

A personal New Year's Eve invitation that feels more like a tiny animated celebration than a plain event page. Guests explore the invitation and menu, watch fireworks over a night town, and answer a playful RSVP prompt.

The visual direction pairs a deep indigo night sky with pastel colors, a glowing town, Sevillana lettering, and a cartoon portrait of the host.

## Character gallery

<p align="center">
  <img src="gayatri-cartoon.png" alt="Gayatri's waving cartoon character" width="28%">
  &nbsp;&nbsp;
  <img src="gayatri-happy.png" alt="Gayatri jumping happily" width="28%">
  &nbsp;&nbsp;
  <img src="gayatri-sad.png" alt="Gayatri looking sad" width="28%">
</p>

The site switches between these character illustrations for the idle, happy, and sad states, then moves the character around the page with CSS animation.

## What guests experience

1. **Invitation:** Host and party details, a live countdown to December 31 at 8:00 PM, and the invitation to continue.
2. **Menu:** Momos are announced up front; the rest of the menu is saved for party attendees.
3. **RSVP:** Guests choose Yes or No.
   - **Yes:** The guest enters their name, sees the happy celebration, and the name and Yes response are submitted to Google Forms.
   - **No:** The guest sees the three playful No screens first. The final screen asks for their name, then submits the name and No response to Google Forms.

```mermaid
flowchart TD
    A[Invitation and countdown] --> B[Menu]
    B --> C{RSVP}
    C -->|Yes| D[Enter name]
    D --> E[Submit Yes to Google Forms]
    E --> F[Happy character and fireworks]
    C -->|No| G[Are you sure?]
    G --> H[One last plea]
    H --> I[Happy New Year ending]
    I --> J[Enter name]
    J --> K[Submit No to Google Forms]
```

## Highlights

- Dark, pastel night theme with a hand-drawn town skyline and glowing windows.
- Live countdown that targets the next December 31 at 8:00 PM in the visitor's local time.
- Fireworks launch automatically, respond to sky taps, and return in a celebration burst after an RSVP ending.
- Custom character poses for happy, sad, and idle states, with roaming and jumping motion.
- Three-page invitation, menu, and RSVP flow that works on desktop and mobile.
- Reduced-motion CSS support and no build step or JavaScript dependencies.
- Direct background submission to the linked Google Form; the form itself is not displayed to guests.

## RSVP data and notifications

Each completed RSVP sends the guest name and `Yes` or `No` selection to the Google Form's response endpoint. The linked Google Sheet receives the form response. The page also keeps a local RSVP record in the visitor's browser; the Google Sheet is the shared response list.

- [Open the RSVP form](https://docs.google.com/forms/d/e/1FAIpQLScZNeA9O6-AQnQAJHo_zVmF0rL5-tguJLTy_xWll2Zhcgixdg/viewform?usp=sharing)
- [Open the linked response sheet](https://docs.google.com/spreadsheets/d/1u9TSnPx9J3HH9MhxGNQegSNecY-RTHYLGZKtNnHS9ls/edit?usp=sharing)

To receive an email for each new response, open the form in edit mode and enable **Responses → More → Get email notifications for new responses**. Turn on notifications for that email account on your phone to see the alerts there.

The website expects the form to keep these fields and answer labels:

| Form question | Expected values |
| --- | --- |
| `Name` | Short answer |
| `Coming or not` | `Yes` or `No` |

If you rename these questions, remove a field, or change the choice labels, update the form field IDs and submitted values in the page script too.

## Run locally

Keep `index.html` and the three character PNGs together. The hero image lives in `assets/` for this README.

From this folder, start a small local web server:

```powershell
py -m http.server 8000
```

Then open <http://localhost:8000/>.

The page uses Google Fonts for Sevillana lettering, so the font needs an internet connection. The rest of the page is plain HTML, CSS, JavaScript, and local image assets.

## Deploy to Vercel

The repository includes `vercel.json` with the project root as the static output directory and no build step. In Vercel, import this repository and use the repository root as the **Root Directory**. The site is plain HTML, CSS, and JavaScript, so no framework, install command, or build command is needed. Vercel serves `index.html` from the root.

## Deploy to GitHub Pages

The repository root is ready to publish. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, then select the `main` branch and `/ (root)` folder. Save the settings. GitHub Pages serves the root `index.html`; `.nojekyll` keeps the static files from going through Jekyll processing.

## Files to publish

This is a static site with no build command. Keep `index.html`, `vercel.json`, `.nojekyll`, and these three character images in the repository root:

- `gayatri-cartoon.png`
- `gayatri-happy.png`
- `gayatri-sad.png`

The `assets/new-year-hero.png` image is used by this README. The previous long HTML filename redirects to `index.html` for compatibility. After deploying, open the live site and submit a real test RSVP, then remove that test row from the response sheet if you do not want it counted.

## Project files

```text
.
├── index.html                             # Deployment entry point and complete invitation site
├── New Year’s Eve Party Invitation.html   # Redirect to index.html for compatibility
├── vercel.json                            # Vercel static-site configuration
├── .nojekyll                              # Publish raw static files on GitHub Pages
├── gayatri-cartoon.png                    # Idle and waving character pose
├── gayatri-happy.png                      # Happy jumping pose
├── gayatri-sad.png                        # Sad pose for the No screens
├── assets/
│   └── new-year-hero.png                  # README hero artwork
└── README.md
```

## Built with

- HTML, CSS, and vanilla JavaScript
- Canvas fireworks and CSS character animation
- [Sevillana from Google Fonts](https://fonts.google.com/specimen/Sevillana)
- Google Forms and its linked Google Sheet for RSVP collection
