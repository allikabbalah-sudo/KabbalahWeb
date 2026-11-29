# Cohen Family — Kabbalistic Relationship & Marriage Guidance Landing Page

A responsive static landing page ready for Vercel.

## Files
- `index.html` — complete landing page, styles, responsive navigation and Formspree lead form
- `privacy.html` — starter privacy policy page
- `vercel.json` — Vercel static hosting configuration
- `package.json` — minimal project scripts

## Form integration
The form posts to:

`https://formspree.io/f/xppdeper`

It uses Formspree's JSON/AJAX submission pattern. The form includes:
- Full name
- WhatsApp number
- Email
- Relationship situation
- Main goal
- Optional message
- Honeypot spam field (`_gotcha`)

Client-side validation requires at least one contact method (WhatsApp or email).

Before launch:
1. Sign in to Formspree and verify that `xppdeper` is the intended form endpoint.
2. Submit a test lead and confirm it appears in the correct Formspree inbox.
3. Replace or supplement the privacy policy contact instructions with a real, monitored contact method and verify the policy against your actual practices.
4. Add your final custom domain and social sharing image if desired.

## Deploy to Vercel
1. Extract the ZIP.
2. Upload the project to a GitHub repository, or use Vercel's project import flow.
3. In Vercel, create a new project and select the repository.
4. Framework preset: **Other**.
5. Build command: leave empty (or use `npm run build`).
6. Output directory: `.`.
7. Deploy.

No environment variables are required for this static version.


## Contact links
- Floating WhatsApp button: https://wa.me/972552627612
- Contact and privacy email: Alli.kabbalah@gmail.com

The WhatsApp button opens a direct chat in a new tab. Email links open the visitor’s email application. Formspree notification delivery is managed in the Formspree account settings, separately from the public contact email displayed on the site.
