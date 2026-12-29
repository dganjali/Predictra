# Predictra landing page

React and Vite site with a waitlist form.

```bash
npm install
npm run dev
```

The form posts to `api/waitlist.js`, which saves signups to Airtable when these are set:

- `AIRTABLE_API_KEY`
- `AIRTABLE_BASE_ID`
- `AIRTABLE_TABLE_NAME` (optional, defaults to `Waitlist`)
