# About And Contact

Sources:

- `src/pages/about.astro`
- `src/pages/contact.astro`

## About Page

The about page covers:

- Why Boka exists.
- What Boka cares about.
- How Boka thinks about the product.
- A prompt to get in touch.

## Contact Page

The contact page includes:

- Contact page header.
- Form fields: name, email, subject, message.
- Local success state.
- Contact channels (email, barber demo) and response expectations.

The form has no handler. It validates locally and shows a success state, and the page carries a notice saying the handler is not connected yet. Keep that notice until it is.

## QA

- Verify form fields are labeled.
- Verify required fields work.
- Verify success feedback appears.
- Verify the form does not read as a working submission.
- Verify both pages work in light and dark mode.
