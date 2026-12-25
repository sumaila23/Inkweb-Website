# Inkweb Solution Technology Website — Technical Documentation

## 1. Project overview
This is the official multi-page website for Inkweb Solution Technology. Its purpose is to present the business, explain its services, show selected projects and receive enquiries.

## 2. Current brand and positioning
- Business name: Inkweb Solution Technology.
- Tagline: Smart Technology. Practical Solutions. Business Growth.
- Colours: navy `#0B1F3A`, sky blue `#0EA5E9`, light blue `#38BDF8`, white `#FFFFFF`, ice `#F4F8FC`.
- Main services: Web Development & Digital Solutions; IT Support & ICT Solutions; Social Media Management & Digital Media. AI Automation & Business Process Solutions is also presented as a service area.
- Do not represent the business as a registered limited company unless its registration is completed.

## 3. Technology and tools
- HTML5 provides page structure and content.
- CSS3 provides layout, visual design, responsive behaviour and interaction states.
- Vanilla JavaScript controls the responsive navigation and automatic copyright year.
- Google Fonts loads the Inter typeface.
- Visual Studio Code is the editor; Live Server is used for local browser preview.
- Git and GitHub maintain source control; Vercel hosts the deployed website.
- Formspree processes website enquiries.

## 4. Project structure
```text
Inkweb Solution/
├── index.html
├── about.html
├── services.html
├── portfolio.html
├── contact.html
├── style.css
├── script.js
├── README.md
├── assets/
│   ├── branding/
│   │   ├── inkweb-primary-color.svg
│   │   ├── inkweb-primary-color.png
│   │   └── inkweb-symbol-color.svg
│   ├── icons/
│   │   └── favicon.ico
│   └── images/
│       └── inkweb-hero.webp
└── docs/
    ├── technical-documentation.md
    └── user-maintenance-guide.md
```

## 5. Page responsibilities
- `index.html`: homepage, hero image, service summaries, audiences, reasons to work with Inkweb, process and contact call-to-action.
- `about.html`: company introduction, mission, vision and core values.
- `services.html`: detailed descriptions of service areas and service process.
- `portfolio.html`: selected independent projects, community initiatives and organisational work. These must not be described as commissioned client projects unless verified.
- `contact.html`: contact information and enquiry form.

## 6. Shared header and footer
All pages use a consistent navigation structure and the primary SVG brand logo at `assets/branding/inkweb-primary-color.svg`. The favicon is `assets/icons/favicon.ico`. Footer links lead to the corresponding HTML pages.

## 7. Homepage hero and image asset
The homepage uses `assets/images/inkweb-hero.webp` as a responsive image beside the main headline and calls to action. Alternative text describes the technology workspace shown. The image is served locally from the project and does not depend on a third-party image URL.

## 8. CSS design system
`style.css` contains global reset rules, colour variables, reusable containers, buttons, page sections, cards, footer styling and responsive media queries. The hero uses a two-column desktop layout and collapses to one column on narrower screens. The existing page-specific classes are retained for the About, Services, Portfolio and Contact pages.

## 9. JavaScript behaviour
`script.js` is shared by all pages. It checks that the mobile menu button and navigation exist before attaching listeners. It toggles the navigation's `open` class, updates accessibility attributes, closes the menu after a link is selected and responds to the Escape key. It also sets the current year in the `#currentYear` element when that element exists.

## 10. Contact form integration
The contact form in `contact.html` submits using POST to the existing Formspree endpoint `https://formspree.io/f/myejlgll`. The form includes name, email, organisation, service, subject and message fields, a custom email subject and a honeypot field named `_gotcha`. The endpoint must not be changed without creating and testing a replacement Formspree form. The owner has previously confirmed that a test submission worked.

## 11. Local setup and testing
1. Open the project folder in Visual Studio Code.
2. Run `index.html` with Live Server.
3. Check every navigation link and page.
4. Test the menu at desktop and mobile widths, including the Escape key.
5. Confirm the logo, favicon, hero image and footer appear.
6. Check the copyright year.
7. Submit a test enquiry on the contact page and verify receipt through Formspree.
8. Inspect the pages at desktop, tablet and mobile widths.

## 12. GitHub and Vercel deployment
The project is connected to the GitHub repository `sumaila23/Inkweb-Website` and the Vercel project `inkweb-website`. The established workflow is to commit and push changes to the connected production branch (currently `main`):

```bash
git add .
git commit -m "Describe the website update"
git push
```

Vercel should deploy the pushed production-branch changes automatically. Confirm the deployment status in Vercel after pushing.

## 13. Known checks before production release
- Verify the final deployed domain and page URLs.
- Re-test the contact form on the deployed website.
- Check all page navigation and asset paths.
- Check responsive layouts on a real mobile device.
- Review contact details before publishing any new phone number, email address or physical address.
- Confirm any portfolio description is accurate and does not imply an unverified client relationship.

## 14. Change record — homepage and brand integration
- Rebuilt `index.html` as a dedicated homepage instead of mixing About-page content into it.
- Corrected the homepage page title and meta description.
- Added the supplied primary logo to the shared header and footer across the site.
- Added the supplied favicon to all pages.
- Integrated the supplied hero image into a responsive homepage hero layout.
- Corrected page navigation and service links to point to their dedicated pages.
- Moved this documentation from the images folder into `docs/`.
- Preserved the existing Formspree contact endpoint and form fields.
