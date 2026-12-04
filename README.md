# Glow Theory Analytics Lab

A fictional skincare storefront built as a hands-on learning environment for Google Tag Manager (GTM), Google Analytics 4 (GA4), and Looker Studio.

## Files
- `index.html` — complete responsive demo storefront. HTML, CSS, and JavaScript are in one file.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing for this static site.

## Publish with GitHub Pages
1. Upload `index.html`, `README.md`, and `.nojekyll` to the **root** of your repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/(root)`, then click **Save**.
5. Wait for the deployment to finish. The site URL should be:
   `https://kariukihaskins-commits.github.io/glow-theory-analytics-lab/`

## Analytics practice events
The page pushes these custom events to `window.dataLayer`:
- `demo_page_loaded`
- `navigation_click`
- `add_to_cart`
- `view_cart`
- `begin_checkout`
- `newsletter_signup`
- `generate_lead`

These events are prepared for GTM practice. **No GA4 data is sent yet.** After publishing, create a GTM web container, then we'll add its container snippet and configure GA4 tags and event triggers together.

## Demo limitations
- This is a fictional practice store.
- Forms are client-side demonstrations only. They do not send or store submissions.
- Checkout is simulated. No payment is collected.
- Product prices and currency are sample content.
- The cart is held in browser memory and resets when the page is refreshed.
