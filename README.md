# Sharvaj Tech Solutions website

Responsive static website for Sharvaj Tech Solutions. Built with plain HTML, CSS and JavaScript; no framework, build step, paid package or backend is required.

## Included pages

- `index.html` — home
- `about.html` — business profile
- `services.html` — services
- `products.html` — product directory
- `products/dairymitra.html` — DairyMitra product page
- `products/abc-123-kids.html` — ABC 123 Kids Learning App product page
- `privacy/dairymitra.html` — DairyMitra privacy policy
- `privacy/abc-123-kids.html` — ABC 123 Kids Learning App privacy policy
- `contact.html` — contact details and email-based enquiry form
- `privacy.html` — privacy policy directory

## Publish free with GitHub Pages

1. Sign in to GitHub.
2. Create a **public** repository named `sharvaj-tech-solutions`.
3. Extract this ZIP and upload all files and folders to the repository root (the `index.html` file must be at the root).
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for the deployment to finish. Your project site URL will normally be:
   `https://atulpawar11.github.io/sharvaj-tech-solutions/`
   Replace `atulpawar11` if your GitHub username differs.
8. Open the site and test every page, especially both privacy policy URLs. GitHub Pages supports HTTPS; enable **Enforce HTTPS** in Settings → Pages when the option is available.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Google Play Console checklist

For each app, enter its own published privacy policy URL in the app's Privacy policy field in Play Console. Also link the policy from inside the app. Verify the Data safety form against the exact release build and every SDK / permission / integration it contains. Apps with account creation may also need an accessible account deletion request path and an in-app deletion flow.

Suggested URLs after publishing:

- DairyMitra: `https://atulpawar11.github.io/sharvaj-tech-solutions/privacy/dairymitra.html`
- ABC 123 Kids: `https://atulpawar11.github.io/sharvaj-tech-solutions/privacy/abc-123-kids.html`

## Important before publishing

- Confirm that your GitHub username is `AtulPawar11`; edit the README examples if needed.
- Verify that your contact information and business details are correct.
- The app descriptions are based on the product details previously supplied and are intentionally worded as product descriptions, not claims that every feature is already released.
- **Review both privacy policies against the exact production apps before using them in Play Console.** A privacy policy must accurately describe all data collected/accessed/shared by the app and its SDKs. In particular, update ABC 123 Kids policy before adding AdMob or any analytics SDK. Update DairyMitra policy before enabling cloud sync, remote backups, SMS integrations or other network services.
- The contact form opens the visitor's default email application using `mailto:`. It does not send form data to a website server.
- No Google Play Store listing URLs have been fabricated. Add the real listing URLs to the product pages after the apps are published.
