# Practical Kabbalah Guidance Landing Page

A static landing page that collects requests for a free reading and case assessment. No build step, packages or server code are required.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Landing page, styles, form and script |
| `privacy.html` | Privacy Policy |
| `README.md` | This guide |

## Publish

1. Complete the checklist at the end of this guide.
2. Upload `index.html` and `privacy.html` to the same folder on any static web host.
3. Open the live `https` address and send a test request.

To preview the design locally, open `index.html` in a browser. Test form submissions on the live site.

## Form

Submissions are sent to Formspree at `https://formspree.io/f/xppdeper`.

| Field | Name sent | Rule |
| --- | --- | --- |
| Full Name | `name` | Required |
| WhatsApp Number | `whatsapp` | WhatsApp or email required; 7 to 15 digits |
| Email Address | `email` | WhatsApp or email required; valid format |
| Situation | `situation` | Optional; up to 1500 characters |

Empty fields are not sent. Each request includes the subject "New free reading request". The hidden `_gotcha` field helps block spam.

To change the endpoint, update both places in `index.html`:

1. `CONFIG.endpoint` in the script
2. The `action` attribute of the form with the id `lead-form`

## Troubleshooting

When Formspree rejects a request, the page shows an error code. The browser Console (F12) shows the details.

| Symptom | What to check |
| --- | --- |
| Error code 403 | In the Formspree form settings, check reCAPTCHA and any domain restriction |
| Error code 422 | Check the submitted values and the Console message |
| Error with no code | Check the connection, ad blockers and that you are testing on the live site |
| Success but no email | Check the Formspree submissions list, notification address and spam folder |

## Editing

* **Text:** edit the HTML in `index.html`. Keep the disclaimers, and do not add guaranteed outcomes.
* **Colors and fonts:** edit the variables under `:root` in the `style` block. `privacy.html` has its own copy of the styles, so update both files.
* **New form field:** add an input with a `name` attribute. For validation, add a rule to `rules` and copy the error element pattern used by the existing fields. To show it in the confirmation, add it to `labels`.

## Analytics

The script adds these events to `window.dataLayer` and also dispatches them as `pkg:track` events on `document`:

| Event | When |
| --- | --- |
| `cta_click` | A reading button is clicked |
| `form_start` | The visitor first enters the form |
| `form_invalid` | Validation fails |
| `lead_submitted` | Formspree accepts the request |
| `form_error` | Sending fails |

Google Tag Manager (`GTM-5BJ6KJS8`) is installed on both pages. The events reach an analytics tool only after you configure tags in the container: create a Custom Event trigger for each event name and publish the container. Do not add personal details to events. If you add analytics or advertising tags, update the Privacy Policy and check whether visitor consent is required.

## Checklist Before Launch

* [ ] Replace `[Business Name]`, `[Contact Email]` and `[Retention Period]` in `privacy.html`
* [ ] Have the Privacy Policy reviewed by a lawyer
* [ ] Confirm that the experience described under "Who Reads Your Case" is accurate
* [ ] Send test requests with only a phone number and with only an email
* [ ] Confirm that both arrive
* [ ] Check the page on a phone and a computer
* [ ] Review advertising platform policies before running paid campaigns

## Custom Domain (Vercel)

1. Buy a domain, then add it in the Vercel project under **Settings**, then **Domains**.
2. Add the DNS records that Vercel shows at your domain provider.
3. Choose one primary address (with or without `www`) and redirect the other to it. Also redirect the `vercel.app` address.
4. In the `head` of `index.html` and `privacy.html`, add a `link` tag with `rel="canonical"` pointing to the full address of that page.
5. In `index.html`, add an `og:url` meta tag with the same home page address.
6. If Formspree restricts domains, add the new domain.
7. Send a new test request and check every link.

Add more languages or separate pages only after the main page converts well.
