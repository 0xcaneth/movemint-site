# MoveMint Release Legal Notes

These files are working release drafts, not legal advice.

## V1 Decision

For the first App Store release:

1. Publish the MoveMint Privacy Policy as a public web page.
2. Publish the MoveMint Support page as a public web page with a real contact method.
3. Use Apple’s Standard End User License Agreement unless MoveMint later needs a custom EULA reviewed for the product and jurisdictions being served.
4. Add an easily accessible in-app Privacy Policy link before App Store submission.
5. Keep App Store privacy answers aligned with the actual shipped data flows.

## Draft Files

- `docs/legal/privacy-policy.md`
- `docs/legal/support.md`

Before publishing, replace:

- `[Privacy Policy URL after publishing]`

The current support contact for the first public draft is:

- `canacar192@icloud.com`

## Current V1 Data-Flow Assumptions

The drafts assume the currently reviewed MoveMint v1 app state:

- no MoveMint backend or account system
- no third-party analytics SDK
- no advertising or tracking SDK
- local device storage for preferences, schedule, reminders, and progress
- local notifications when the user opts in
- StoreKit 2 subscriptions for Pro entitlement
- Apple Watch companion sync through Apple system frameworks when used

If any of those assumptions change before release, update the published pages, privacy manifest review, and App Store privacy answers before submission.

## Where The URLs Will Be Used

Once public URLs exist:

- App Store Connect App Privacy: Privacy Policy URL
- App Store Connect app metadata: Support URL
- MoveMint in-app Settings: Privacy Policy and Support links
- Paywall or subscription legal area: Privacy Policy plus the selected Terms/EULA route

## Publishing Without A Domain

The first release does not require a purchased MoveMint domain. A public static
host is enough as long as the pages are reachable without authentication and the
URLs remain stable for App Store review and users.

One low-cost route is GitHub Pages with the `docs` folder as the Pages source.
With that setup, the web-ready pages in this repo are:

- `docs/privacy/index.html`
- `docs/support/index.html`

The exact public URLs depend on the GitHub repository and Pages settings used
for publishing.

## Suggested Future Domain Shape

If MoveMint later gets its own domain, a clean structure would be:

- `https://[your-domain]/movemint/privacy`
- `https://[your-domain]/movemint/support`

Do not submit placeholder or private-file URLs to App Store Connect.
