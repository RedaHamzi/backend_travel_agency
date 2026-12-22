# Backend Travel Agency

A Flask REST API for a travel agency: user accounts, travel and accommodation listings, orders, simulated payments, reviews, tickets, and favorites.

## Overview

This repository contains the Python backend for a travel booking project. It exposes JSON endpoints under `/api/*`, uses JWT bearer authentication for protected operations, stores data in SQLite through SQLAlchemy and Flask-Migrate, and handles image uploads for travel and accommodation records and profile pictures.

The API is a standalone backend; no frontend is included in this repository. It was built as an academic/learning project and is **not production-hardened** - see [Security notes](#security-notes).

## Tech stack

- **Framework:** Python, Flask 3, Flask-SQLAlchemy, Flask-Migrate (Alembic)
- **Auth:** Flask-JWT-Extended (30-day access tokens), Werkzeug password hashing
- **Email:** SMTP confirmation and password-reset codes
- **Database:** SQLite (`instance/yourdatabase.db`)
- **Other:** Flask-CORS, Pillow and supporting imaging/data packages pinned in `requirements.txt`

## Data model

| Model | Purpose |
| --- | --- |
| `User` | Client/admin/super-admin accounts, profile fields, wallet and blocking state |
| `Travel` | Travel packages with images and filterable details |
| `Accomodation` | Accommodation listings with images |
| `Order` | Booking orders linked to users and travel/accommodation records, including price calculation and cancellation |
| `Payment` | Simulated payment records with validation state |
| `Review` | User/admin reviews |
| `Ticket` | Support or booking tickets |
| `Favorite` | Reserved favorites model/blueprint; its routes are not implemented yet |

Schemas live in `models/`; Flask-Migrate migration history is in `migrations/`.

## API overview

All routes are prefixed with `/api`. Protected routes expect `Authorization: Bearer <token>` where noted by the route implementation.

| Blueprint | Prefix | Endpoints |
| --- | --- | --- |
| Users | `/api/user` | `verify-reg`, `add-client`, `login`, `get-user/<id>`, `get-all-users`, `get-users-by-filter`, `update-user`, `delete-pfp`, `block-user/<id>`, `unblock-user/<id>`, `promote-to-admin/<id>`, `turn-to-user/<id>`, `remove-admin/<id>`, `create-admin`, `createsuperadmin`, and the three `forgot-password/*` steps |
| Travel | `/api/travel` | `add-travel`, `update-travel/<id>`, `remove-travel/<id>`, `filter-travels` |
| Accommodation | `/api/accomodation` | `create-accomodation`, `get-accomodation/<id>`, `update-accomodation/<id>`, `delete-accomodation/<id>`, `filter-accomodations` |
| Orders | `/api/order` | `add-order`, `update-order/<id>`, `cancel-order/<id>`, `filter-orders` |
| Payments | `/api/payment` | `create-payment`, `get-payment/<id>`, `get-payments`, `get-payments-by-filter`, `update-payment/<id>`, `delete-payment/<id>`, `validate-payment/<id>` |
| Reviews | `/api/review` | `create-review`, `get-reviews`, `get-review/<id>`, `update-review/<id>`, `delete-review/<id>` |
| Tickets | `/api/ticket` | `add-ticket`, `get-tickets-by-filter`, `update-ticket/<id>`, `delete-ticket/<id>` |
| Favorites | `/api/favorite` | Blueprint is registered but currently has no routes |

Travel and accommodation create/update routes read a multipart `json` form field for the record and an optional `img_url` file upload. Profile and listing images are stored under `static/profile_pics`, `static/travel_pics`, and `static/accomodation_pics`.

## Features

- **Two-step registration:** `verify-reg` checks the submitted client data and sends an email confirmation code; `add-client` verifies the code and creates the account with a hashed password.
- **Login and JWT access:** `login` returns user data plus an access token; protected routes read the user id from the JWT identity.
- **Password reset flow:** request a code by email, verify it, then set a new password.
- **Admin account management:** endpoints for creating super-admins/admins, blocking or unblocking users, and changing roles.
- **Travel and accommodation management:** admin-gated create, update, and delete operations with image upload, public detail routes, and filter endpoints.
- **Orders and simulated payments:** create/update/cancel orders, calculate totals from travel/ticket inputs in the order controller, create payments, list payments by filters, and mark payments valid. No real payment gateway is integrated.
- **Reviews and tickets:** CRUD/filter operations for reviews and tickets with role checks on management routes.
- **Profile updates:** multipart user update with optional profile-picture upload.

## Project structure

```text
backend_travel_agency/
|-- app.py                    Flask app, extensions, configuration, entry point
|-- models/                   SQLAlchemy models and shared db instance
|-- controllers/              Business logic for users, travel, orders, payments, etc.
|-- routes/                   Flask blueprints registered under /api/*
|-- migrations/               Alembic migration history
|-- instance/yourdatabase.db  Checked-in development SQLite database
|-- static/                   Uploaded/sample travel, accommodation, and profile images
|-- CodeConfirmation.py       SMTP confirmation-code sender
|-- pics_handler.py           Profile-image helper
|-- secure_password.py        Password-strength helper
|-- requirements.txt          Python dependencies
`-- test.py                   Sample JSON payload for the travel order filter
```

## Getting started

Prerequisites: Python 3.10+ and pip.

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
flask --app app db upgrade
python app.py
```

The development server listens on `http://127.0.0.1:5000` in debug mode.

- `flask --app app db upgrade` applies the checked-in migrations. A populated SQLite file already exists at `instance/yourdatabase.db` for local exploration.
- Registration and password-reset flows send email through Gmail SMTP. The sender credentials are currently configured inside `CodeConfirmation.py`; use a dedicated test account or replace them with environment-based configuration before running those flows.
- Example request bodies can be inferred from the controllers; `test.py` contains a sample filter payload. Use `Content-Type: application/json` for JSON endpoints and `multipart/form-data` for upload endpoints.

## Security notes

This is a learning project and should not be deployed as-is. Before exposing it publicly:

- **Rotate and remove exposed secrets.** `app.py` contains a hardcoded JWT secret and `CodeConfirmation.py` contains hardcoded SMTP credentials. Move them to environment variables (for example through a gitignored `.env` file) and revoke any credentials that have been committed.
- **Restrict CORS.** `CORS(app)` currently allows every origin; limit it to the actual frontend origin(s).
- **Turn off debug mode.** `app.run(debug=True)` is for local development only.
- **Do not return password hashes.** `User.toDic()` includes the `password` field and some routes serialize users, so password hashes can leak in API responses.
- **Harden auth and OTP handling.** Use `secrets` rather than `random` for verification codes, make code expiry/state robust, and enforce admin/super-admin checks consistently - several state-changing user routes do not verify the caller's role.
- **Stop tracking local databases.** Remove `instance/yourdatabase.db` from version control, add it to `.gitignore`, and keep local data out of commits.

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate license from the copyright holder. Third-party dependencies remain under their respective licenses.
