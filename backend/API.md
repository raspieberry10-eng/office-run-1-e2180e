# APIs of this project

Base address: https://zealous-scorpion-137.convex.site

- `GET /api/office-run-1-e2180e/tests` list (public)
- `GET /api/office-run-1-e2180e/branches` list (public)
- `POST /api/office-run-1-e2180e/appointments` send, fields: patient*, phone*, test*, branch*, date*, time*, email
- `POST /api/office-run-1-e2180e/home_visits` send, fields: patient*, phone*, test*, visit_address*, date*, time*, email
- `POST /apimanage/office-run-1-e2180e` admin: list, add, edit, delete, status (needs the admin password)

The database and the code that serves these APIs are the office's API engine (Convex).
