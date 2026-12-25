# Website User and Maintenance Guide

## Editing website text
Open the relevant HTML page in Visual Studio Code and edit the text between the HTML tags. Keep the existing tags and class names unless you also intend to update the stylesheet.

## Updating the logo or favicon
The shared header and footer use `assets/branding/inkweb-primary-color.svg`. Replace the asset only if the new logo keeps the same filename, or update the image paths in all five HTML pages. The browser icon is `assets/icons/favicon.ico`.

## Updating the homepage hero image
Replace `assets/images/inkweb-hero.webp` with the approved image using the same filename, or change the `src` in `index.html`. Keep a wide image so it displays well beside the hero text.

## Updating services and portfolio
Edit the corresponding content in `services.html` and `portfolio.html`. Describe project ownership and client relationships accurately. Do not add testimonials, awards, client logos or results unless they are verified and approved for publication.

## Contact form
The form is connected to Formspree at `https://formspree.io/f/myejlgll`. Do not change the endpoint or field names casually. After any form change, submit a test enquiry and confirm that it arrives.

## Previewing changes
Save the file and use Live Server in Visual Studio Code. Check the page on desktop and mobile widths. Test navigation, buttons, images and form submission.

## Publishing updates
After testing, use the project terminal:

```bash
git add .
git commit -m "Describe the update"
git push
```

Then check the Vercel deployment and open the live website to confirm the changes.
