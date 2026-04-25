# Halleluyah Optical POS — Upgrade Pack 2

This pack adds advanced modules to your existing `halleluyah-optical-pos-full` project.

## New features included
1. Receipt printing support for 58mm/80mm thermal printers
2. CSV/Excel reporting exports
3. PostgreSQL backup and restore scripts
4. Bulk lens power upload
5. Barcode-ready inventory fields
6. Advanced reporting endpoints
7. Expense recording
8. Debtor aging report

## How to apply
Copy the folders/files in this upgrade pack into your main project.

Recommended order:
1. Copy `server/src/advancedRoutes.js`
2. Copy `server/src/advancedSchema.js`
3. Update `server/src/index.js` using `PATCH_NOTES_INDEX.md`
4. Copy `client/src/AdvancedModules.jsx`
5. Update `client/src/App.jsx` using `PATCH_NOTES_APP.md`
6. Copy `templates/`
7. Copy `scripts/`
8. Commit and push to GitHub
9. Redeploy on Render
