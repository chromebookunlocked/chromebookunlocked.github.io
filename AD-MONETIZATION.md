# AdSense monetization operations

The site uses Google AdSense exclusively. Shared placement, loading, deduplication, and fill diagnostics live in `src/utils/adProviders.js`.

## Configuration

- Publisher: `ca-pub-7012225982160223`
- Responsive horizontal slot: `1040490510`
- Responsive vertical slot: `6968650790`
- `ads-config.json` is locked to the `adsense` provider.
- `ads.txt` authorizes only the site's AdSense publisher record.

The AdSense library loads through the standard async script on the homepage, game landing pages, public arcade template, legal pages, and embedded game HTML. Manual ad requests on the site's landing pages still wait for the Turnstile verification gate. Static and dynamically inserted units share the same deduplicated runtime, and below-the-fold units use proximity loading.

Run `npm run build` after changing ad code. Post-build checks validate every generated page, confirm both supplied slot IDs, reject Monumetric remnants, exercise request deduplication and fill reporting, and verify `ads.txt` consistency.

## Consent and policy

Google's certified consent-management platform and privacy messages must be enabled in AdSense for regions where consent is required. Do not fabricate consent strings or replace Google's native anchor with a floating display unit. Keep ad containers visually separated from game controls and navigation.

In Europe (EEA, United Kingdom, Switzerland) Google's consent dialog, served by the AdSense script through Privacy & messaging, is the only consent dialog: it collects the IAB TCF consent that every ad request must carry (the Policy Center "User consent requirement: low coverage" issue), and with Consent Mode enabled in the European regulations settings it also updates Google Analytics. The site's own banner in `assets/cookie-consent.js` stays out of the way on pages that load the AdSense script; the footer's Cookie Settings link reopens Google's dialog there. The banner still serves pages without the AdSense script and visitors outside Europe.

To check the dialog on the live site from Europe, open any page with `?fc=alwaysshow&fctype=gdpr` in a browser without cookies for the site; Google's dialog must appear.
