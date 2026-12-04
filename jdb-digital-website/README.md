# JDB Digital website starter

This is a responsive, single-page website prototype based on the supplied master brief.

## Included
- Responsive layout and mobile navigation
- Home, About, Services, Portfolio, Pricing, FAQ and Contact sections
- Portfolio category filters
- Pricing buttons that prefill the enquiry form
- Social media packages specify weekly posting frequency (2, 3 or 4 posts per week)
- Form validation
- WhatsApp handoff logic with an intentional configuration guard
- SEO title, description and mobile viewport metadata

## Required before publishing
1. Replace `2547XXXXXXXX` in the `WHATSAPP_NUMBER` constant in `index.html` with the verified business WhatsApp number in international format, digits only.
2. Add the official business email and contact details in the contact section.
3. Connect the enquiry form to a real backend or form service if enquiries must reach an email inbox or database. The current form deliberately does not display a fake success message.
4. Replace concept portfolio tiles with genuine approved work. The current items are labelled as concepts.
5. Add reviewed Privacy Policy, Terms, cookie notice where applicable, and a service agreement.
6. Confirm package deliverables, exclusions, revisions, payment terms and turnaround times before publishing.
7. Configure analytics and consent only after adding the relevant privacy disclosures.

## Preview
Open `index.html` in a modern browser. No build step is required.

## Important limitation
This is a front-end starter, not a deployed production website. It does not include hosting, a CMS/admin dashboard, secure database, email notifications, or a live form backend. Those require selecting a hosting and backend provider and configuring credentials.
