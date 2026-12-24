RFS Client Hub V1.8 — Calendar Update

This build carries forward the existing RFS Client Hub V1.5/V1.7 app and adds the Calendar module.

Calendar features:
- Bottom navigation includes Calendar.
- Automatically generated client birthday reminders (annual recurrence).
- Automatically generated waiting-period milestone reminders from each policy start date.
- Client profiles include Birthday and multi-select Waiting Period Reminders fields.
- Client list includes a Waiting Period view.
- Calendar category filters can be toggled on/off; category names and colours are editable.
- Custom categories and manually added calendar events are supported.
- Dashboard includes a compact calendar with the same category filters.

Data compatibility:
- Existing localStorage database key and existing records are retained.
- New fields are additive: birthday, waitingPeriodSelections, calendarCategories, calendarEvents.
- Existing clients and policies remain in the same database structure.

Deployment:
1. Extract this ZIP.
2. Upload index.html, manifest.webmanifest, and sw.js to the same GitHub Pages folder/repository root.
3. Open the published site and reload. Existing data remains on the same browser/device storage; export a backup before switching builds as a precaution.
