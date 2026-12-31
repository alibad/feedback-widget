# Feature Modes and Toggles

A product surface starts from the default reporting experience in [SKILL.md](../SKILL.md). Build from Core only for a bare or setup-blocked install. Turning off a capability that already exists needs the owner's explicit yes.

This governs a first install into an unknown host. A surface that is already a shipping product's own feedback widget is held to the higher, platform-specific floor in [platform-baselines.md](platform-baselines.md) instead — the full capture set on web, and every tool the platform supports on native mobile. The table below still describes how each capability is wired; the baseline decides which ones a product surface owes.

## Core

Core includes:

- one note, and sanitized route/page context with quiet device details;
- optional web element metadata;
- server-side tracker issue creation.

Core has no screenshot bytes, media fields, attachment controls, storage code, diagnostics collector, notification email, or media Permissions-Policy changes. Element selection records metadata only. Never inline a screenshot as base64 in the issue body.

## Media capabilities

Each capability can be enabled independently:

| Capability | Client state/UI | Server/storage |
|---|---|---|
| Element screenshot | optional `capture.screenshot` while drafting | validate and upload image, then discard base64/blob |
| Screenshot + annotation | capture/annotator state | image upload |
| Pinpoint | pinpoint state and selector option | image upload |
| Screen recording | recorder, stream, timer, preview URL | video upload |
| Voice note | recorder, stream, timer, preview URL | audio upload |
| Image attachment | allowlisted image picker/drop | image upload |
| Document attachment | allowlisted document picker/drop | type/signature validation and upload |

If storage is absent or its visibility has not been chosen, omit every media control. Do not render controls that fail only after the user has invested effort.

When a capability is omitted, also omit its state, permission request, payload field, cleanup code, server branch, and package dependency. Hidden UI alone is not a feature boundary.

## Diagnostics

Route/page, app version, device type, system, browser, screen size, and language always go with a report, silently. DOM, console, and network diagnostics are separate opt-ins and default off. Do not initialize collectors for capabilities that are not enabled.

## Notifications

Resolution notifications require a provider, a verified close-event source, and server-side recipient storage. If any is missing, omit the email field and show no nonfunctional checkbox.

## Responsive behavior

Do not use a single `isMobile` flag as a security or capability check. Use feature detection plus input modality/layout checks:

- `getDisplayMedia` availability determines web screen capture;
- `MediaRecorder` and supported MIME types determine recording;
- `(pointer: coarse)` helps choose touch UI;
- viewport width and safe-area insets shape layout.

Always keep the text path usable when an optional capability is unavailable or denied.
