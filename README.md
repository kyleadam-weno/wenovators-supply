# Wenovators Supply website

Built files for https://supply.wenovators.com, served by GitHub Pages.

This is a copy of the site as it was published on AWS Amplify (December 2026). The original
source code was not found, so these are the finished files. One change: the logo loads
directly instead of through Next.js's image server, which static hosting doesn't have.

The contact form sends enquiries through Web3Forms, using the same access key as the main site
(the key is public by design). The handler is patched into
`_next/static/chunks/pages/contact-9300e739277fa388.js`; the original only logged to the console.
