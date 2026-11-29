# Deployment and release checks

The maintainer reports an existing production deployment and completed functional testing for the tested workflows. This repository does not specify the live URL, exact deployed commit or hosting configuration.

- Use a clean checkout, Node.js 22 and pnpm 10.18.0.
- Run frozen-lockfile installation, TypeScript checks, tests, production build and dependency audit.
- For the Express deployment, verify GET /api/health and the rendered homepage in a clean environment.
- Review generated assets for development-only debugging files and unused scaffolding.
- Use HTTPS, appropriate security headers and a restricted production environment.
- Keep optional GA disabled unless consent and privacy requirements are addressed.
- Confirm the public URL and operator details before adding canonical URL, social preview URL, sitemap or deployment-specific privacy notice.
- Capture authentic, redacted desktop and mobile screenshots before including them in the README.
- Verify official references periodically and update the recorded source-review date only after actual checks.
- Set the repository homepage and topics in GitHub settings.
- Verify the exact deployed version and commit before publishing a GitHub Release. Do not redeploy the application solely to update repository documentation.

Suggested release name: TIE calmly v1.0.0. A repository release is separate from the existing website deployment.
