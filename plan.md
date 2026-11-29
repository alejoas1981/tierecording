# Original product plan: TIE calmly

A Russian-language interactive assistant for people in Spain preparing for a TIE card after residence approval. Its primary goal is to turn scattered instructions into clear next steps. It does not retrieve available slots, monitor or book appointments, guarantee an appointment, replace a lawyer or government authority, or calculate deadlines or individual legal status.

## Implementation

React and TypeScript in the existing static template: one page with switchable views. Checklist and manual journal data are stored only in browser localStorage. The service does not request passports, NIE, case numbers, addresses, passwords, SMS codes or scans. Everything is available without signing in. Users follow the official portal independently and verify the applicability and currency of requirements.

Features: step-by-step guidance, a basic document checklist based on police information with instructions to confirm local requirements, a portal button, a removable manual journal, a neutral copyable Spanish message, guidance for urgent cases, official references with a review date, and browser printing. Journal entries are not legal proof or a guarantee of deadline compliance. External links should open in separate tabs and controls should perform only the promised actions.

Original proposed structure: `client/src/pages/Home.tsx` for composition and tabs, separate TIE data and sections under `client/src/components/tie/`, `client/src/index.css` for styling, and `client/public/alekseysavchenko-routes.json` for the single route. This is the original plan, not an inventory of implemented files. See README for the current structure.

## Design

Three proposed directions: Mediterranean editorial minimalism (0.06), technical stationery minimalism (0.04), and a soft almanac with bulletin elements (0.03). The first was selected.

A contemporary Mediterranean editorial style inspired by printed guides. Principles: calmness, readability, transparent hierarchy and no false promises. Warm cream background, deep ink text and terracotta focus color, with green reserved for neutral progress. A spacious main action area and a narrower context column rather than an even grid. Motifs include numbered steps, stamp outlines and a reminder card. Clear interactive states, visible focus and quick navigation, with short fade transitions and reduced-motion support. Noto Serif headings and Manrope or system sans-serif body type, readable contrast and mobile adaptation. The tone should be dependable, clear, attentive and neither bureaucratic nor alarming. The geometric window symbol represents an open path without reproducing government insignia. Brand color: warm terracotta #bc563b.
