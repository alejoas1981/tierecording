# Security policy

Report suspected vulnerabilities privately through the maintainer's [GitHub profile](https://github.com/alejoas1981) or through GitHub private vulnerability reporting if enabled. If no private channel is available, open a public issue requesting a private contact without disclosing vulnerability details.

Never publish credentials, immigration documents, session tokens or personal user data. Provide a minimal reproducible example, affected version and deployment context, and redact sensitive information.

## Deployment considerations

- Use HTTPS and do not expose the development server publicly.
- Leave optional analytics disabled until the deployment's privacy and consent requirements have been addressed.
- Review dependencies regularly and run repository CI.
- Review unused integration scaffolding and restrict unnecessary endpoints.
- The development debug collector must not be activated in production. Review the generated static assets to ensure unnecessary debugging files are not publicly shipped.
- Keep secrets out of the repository, build arguments intended for public client values and browser bundles.

The project does not promise a response SLA. Functional testing is separate from vulnerability assessment.
