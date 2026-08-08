# Hybryd Work Order Command Center

A professional starter application for a property-services/subcontracting company.

## Current workflow

1. Upload a property-management work-order PDF.
2. The app uses the PDF filename to seed the work-order record.
3. Review/edit the imported job details.
4. Create the job.
5. Assign it to a worker.
6. Worker can be clocked in/out from the job screen.
7. Job moves through New → Assigned → In Progress → Waiting Review → Completed.
8. Original PDF remains attached to the job record in the UI.

## Run locally

Requirements:
- Node.js 20+
- npm

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Important production upgrade

This starter intentionally keeps the demo data in client state so the UI can run immediately after cloning.

Before using it for real company operations, add:
- PostgreSQL + Prisma
- Real authentication and role-based access
- Server-side PDF text extraction/OCR
- Object storage for PDFs/photos
- Real employee accounts
- Persistent time-clock records
- GPS/geofence validation
- Audit logs
- Secure API/server actions
- Notifications
- Invoice/payroll modules

The UI and workflow are structured so those systems can be added without redesigning the core experience.
