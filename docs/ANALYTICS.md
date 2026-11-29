# Analytics configuration

Set `VITE_GA_MEASUREMENT_ID` before building to enable optional Google Analytics 4. Vite embeds the public identifier at build time. An empty value disables GA. Docker accepts the same build argument. Rebuild and redeploy after changing it.

The code records `button_click` with `button_id` and `scroll_depth` with `percent_scrolled` at 25, 50, 75 and 90 percent once per page load. Existing section, checklist, journal, copy, link and print events remain available. Register the parameters as event-scoped custom dimensions if needed. No user-entered text or journal contents are intentionally included in these custom events.

The application currently initializes analytics immediately when configured. Before enabling it in a public deployment, address applicable consent requirements, verify the actual network traffic and document the operator's privacy practices. See [PRIVACY.md](../PRIVACY.md).
