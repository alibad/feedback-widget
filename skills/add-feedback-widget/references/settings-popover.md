# Optional Settings UI

Most products need no settings panel in the composer. Add a compact one only for a resolution notification or a diagnostic class the owner asked for. Do not show inert controls.

**Never** use it to list device details, name the tracker, or summarize the payload. Those belong in the privacy page.

A native app owes the reporter a place to change how the widget *behaves*: whether the floating button shows, whether a screenshot opens feedback, and whether a screenshot is attached. Those are persisted app settings; see the native mobile baseline in [platform-baselines.md](platform-baselines.md).

## Persistence

Do not persist raw diagnostics, media, notification email, or notification opt-in. Non-sensitive display preferences may be persisted through an allowlisted settings object. If the product offers "remember my email," make it a separate explicit choice and prefer the authenticated account email rather than local storage.

## Interaction and accessibility

- Use the host popover/dialog primitive with focus management and Escape handling.
- On small screens, use a sheet or inline section rather than a fragile floating panel.
- Every switch has a visible label and description; do not rely on icons alone.

Read [diagnostics.md](diagnostics.md) and [issue-closed-notify.md](issue-closed-notify.md) for the data behavior behind these controls.
