# WEBD 1000 — 90-minute tokenized CSS demonstration
Open index.html with VS Code Live Server. Fictional example; no external dependencies.

0–10: explain architecture and primitive → semantic → component tokens.
10–20: inspect semantic HTML with stylesheets disabled, then restore links.
20–35: build tokens.css; change --color-primary and predict effects.
35–45: base rules, container, box model and typography.
45–55: header, hero and reusable buttons.
55–65: Flexbox; change justify-content, flex-wrap and flex basis.
65–75: Grid; compare fixed columns with auto-fit/minmax.
75–85: details/summary navigation; test 1280, 768, 375, 320px and keyboard.
85–90: change theme, inspect computed styles, demonstrate validators and git status.

The three-level token architecture extends WS03-04; the separate tokens.css file is a teaching choice. Ordinary media query conditions cannot read var(). Footer and hero have independent component tokens. Use the completed files as a checkpoint, not as a substitute for live coding. Full validation and remediation may require time after class.
