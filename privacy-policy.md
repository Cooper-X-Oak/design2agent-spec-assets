# Design2Agent Spec privacy policy

Effective December 16, 2026

Design2Agent Spec reads the Figma layers in the scope you choose. A document scan loads all pages. The plugin also reads local paint and text styles and color variables. It uses text runs to identify typography and numeric content. It does not change the design file or send design data to an AI service.

## Local data

The plugin processes the scene on your device. The standalone preview uses bundled examples. Settings, semantic color names, guardrail presets, license information and six interaction counts are stored in Figma client storage or browser local storage. The counts measure upgrade views, feature gates, checkout clicks, activations, copies and downloads. You can inspect them under License → Diagnostics. We do not transmit these counts.

Exports may include layer and component names. Copying places an export on the system clipboard. Downloads stay wherever you save them. A recovery backup includes the license key in readable form. Share design exports carefully and keep backups private. The sync manifest does not connect to a repository.

## Network access and data sharing

Design2Agent Spec runs 100% locally on your device with `networkAccess.allowedDomains: ["none"]`. It makes zero network requests, collects no analytics or telemetry, and never transmits your Figma layers, styles, tokens, or local settings to any external server or AI service.

## Retention and choices

All preferences, custom color names, guardrail presets, and local diagnostic counters remain in your Figma client storage (or browser local storage in standalone preview). To remove this data, clear the relevant plugin or browser storage and delete any exported JSON backups. For privacy questions, contact the publisher through the support link on the Figma Community listing.
