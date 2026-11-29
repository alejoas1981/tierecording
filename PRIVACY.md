# Privacy and data handling

This file documents the behavior of the source code. It is not a complete legal privacy notice for any particular hosted deployment.

## Local information

The guide's checklist and manual appointment journal use browser localStorage. They are intended to remain on the device. Users can reset checklist progress, delete journal entries or clear the site's browser storage. The guide does not request passport numbers, NIE, case numbers, addresses, passwords, SMS codes or scans.

## Optional analytics and external services

When a valid `VITE_GA_MEASUREMENT_ID` is configured, the application loads Google's analytics script and records page and interaction data. The custom events use fixed identifiers and do not intentionally include the contents of the checklist or journal. Google Analytics may separately process technical and usage information and use cookies or similar technologies. The site also references Google Fonts. Official links take visitors to independently operated external services.

The existing implementation does not include a verified prior-consent mechanism for Google Analytics. For a public deployment, leave the ID empty until the operator has addressed applicable requirements and provided an appropriate user-facing notice and consent controls.

## Hosting and operator details

Hosting providers and reverse proxies may process request logs. The actual operator's contact details, service URL, hosting arrangements, retention periods, recipients and applicable rights procedures must be supplied by the deployment operator before this document is used as a legal privacy notice. Do not assume the project maintainer is the operator of every deployment.

Report technical privacy issues via the [security policy](SECURITY.md), without sharing sensitive information publicly.
