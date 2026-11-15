# UniBudget Backend

The Django REST API backend for **UniBudget**, a student expense tracker. It provides user accounts with JWT authentication, transactions, monthly budgets, and financial summaries and reports for the Flutter app.

This repository is the **backend (Django REST API)**.

> **Frontend:** [Intesar360/Unibudget](https://github.com/Intesar360/Unibudget) — Flutter app  
> **Live API:** https://unibudget-backend-2.onrender.com

---

## Features

- **Authentication** — register, login, token refresh, logout (refresh token blacklisted), change password, and view / update your profile
- **Transactions** — full CRUD, only ever your own data, with filters by type, category, and date range
- **Budgets** — a monthly spending limit per expense category, with spent, remaining, and percentage used calculated for you
- **Categories** — the category list used by the app, filterable by income / expense
- **Summary** — total income, total expense, and balance, optionally for a date range
- **Monthly report** — income, expense, balance, expenses by category, and transaction count for any month

## Tech Stack

| Part | Technology |
|---|---|
| Backend (this repo) | Python, Django 6.1, Django REST Framework 3.18 |
| Authentication | Django REST Framework Simple JWT (access token 30 minutes, refresh token 7 days, rotated and blacklisted after use) |
| Database | SQLite (`db.sqlite3`) |
| Server | Gunicorn, WhiteNoise for static files |
| Deployment | Render — https://unibudget-backend-2.onrender.com |
| Frontend | Flutter / Dart — [see frontend repo](https://github.com/Intesar360/Unibudget) |

All dependencies are pinned in `requirements.txt`.

## API Endpoints

Base URL (live): `https://unibudget-backend-2.onrender.com`

Every endpoint except `/register/` and `/login/` requires:

```
Authorization: Bearer <access token>
```

### Auth & profile

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/register/` | Create account — `{name, email, password}` → `201 {access, refresh, user}` |
| POST | `/login/` | Log in — `{email, password}` → `{access, refresh, user}` |
| POST | `/refresh/` | Refresh the access token — `{refresh}` → `{access}` |
| POST | `/logout/` | Log out — blacklists the refresh token |
| GET / PATCH | `/me/` | View or update your profile (name, email) |
| POST | `/change-password/` | Change password — `{old_password, new_password}` |

### Transactions

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/transactions/` | List your transactions, newest first |
| POST | `/api/transactions/` | Create a transaction |
| GET | `/api/transactions/<id>/` | Get one transaction |
| PUT / PATCH | `/api/transactions/<id>/` | Update a transaction |
| DELETE | `/api/transactions/<id>/` | Delete a transaction |

Filters (query params): `?transaction_type=income|expense`, `?category=food`, `?date_from=YYYY-MM-DD`, `?date_to=YYYY-MM-DD`

Example transaction:

```json
{
  "title": "Lunch",
  "amount": "250.00",
  "transaction_type": "expense",
  "category": "food",
  "date": "2026-11-15",
  "payment_method": "bkash"
}
```

Note: `amount` is a decimal and is returned by the API as a string (e.g. `"250.00"`). It must be greater than 0.

- **Types:** `income`, `expense`
- **Categories:** income — `salary`, `allowance`, `gift`, `refund`; expense — `food`, `transport`, `bills`, `study`, `other`
- **Payment methods:** `cash`, `bkash`, `debit_card`, `bank_transfer` (optional)

### Budgets

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/budgets/` | List your budgets — filters: `?year=`, `?month=`, `?category=` |
| POST | `/api/budgets/` | Create a budget — `{category, year, month, limit_amount}` |
| GET | `/api/budgets/<id>/` | Get one budget |
| PUT / PATCH | `/api/budgets/<id>/` | Update a budget |
| DELETE | `/api/budgets/<id>/` | Delete a budget |

Budgets can only be set for expense categories, one per category per month. Each budget response also includes `spent`, `remaining`, and `percentage_used` for that month.

### Categories, summary & reports

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/categories/` | All categories with value, label, and type — filter with `?type=income` or `?type=expense` |
| GET | `/summary/` | `{total_income, total_expense, balance}` — optional `?date_from=` / `?date_to=` |
| GET | `/reports/monthly/` | Monthly report — `?year=2026&month=11` (defaults to the current month) |

Monthly report response:

```json
{
  "year": 2026,
  "month": 11,
  "total_income": "7500.00",
  "total_expense": "3200.00",
  "balance": "4300.00",
  "expenses_by_category": [{ "category": "food", "total": "1800.00" }],
  "transaction_count": 14
}
```

## Data Models

**Transaction** — `user` (owner), `title`, `amount` (decimal, 2 places), `transaction_type`, `category`, `date`, `payment_method` (optional). Ordered newest first.

**Budget** — `user` (owner), `category`, `year`, `month`, `limit_amount`, with a unique constraint on user + category + year + month.

Users are Django's built-in user model, using the **email as the username** for login.

## Getting Started (Local)

The Django project is inside the `unibudget_backend/` folder:

```bash
git clone https://github.com/Mehedisohel/Unibudget_backend.git
cd Unibudget_backend

python -m venv venv
# Windows: venv\Scripts\activate
# macOS / Linux: source venv/bin/activate

pip install -r requirements.txt

cd unibudget_backend
python manage.py migrate
python manage.py runserver
```

The API is then running at `http://127.0.0.1:8000`.

### Running it so a real phone can reach it

```bash
python manage.py runserver 0.0.0.0:8000
```

Then set `apiBaseUrl` in the frontend's `lib/services/api_service.dart` to your PC's LAN IP, e.g. `http://192.168.0.103:8000`. For the Android emulator, use `http://10.0.2.2:8000`. To use the live backend instead, set it to `https://unibudget-backend-2.onrender.com`.

### Create an admin user

```bash
python manage.py createsuperuser
```

Or, on the deployment, set `ADMIN_USERNAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` and run:

```bash
python manage.py create_admin
```

Then log in at `/admin/`.

## Project Structure

```
Unibudget_backend/
  requirements.txt
  unibudget_backend/               # Django project root (manage.py lives here)
    manage.py
    unibudget_backend/
      settings.py                  # SQLite, JWT lifetimes, CORS, WhiteNoise
      urls.py                      # /admin/, /api-auth/, and the app routes
      wsgi.py / asgi.py
    transaction/
      models.py                    # Transaction, Budget
      views.py                     # Auth, Transaction & Budget viewsets,
                                   # categories, summary, monthly report
      serializers.py               # Register / login, transaction, budget,
                                   # profile, change password
      auth_serializers.py          # JWT token serializer with email + name claims
      urls.py                      # All API routes listed above
      admin.py
      migrations/
      management/commands/
        create_admin.py            # Deployment superuser from env variables
```

**Design rules:** every view requires authentication by default (only register and login are public), and every queryset is filtered to `request.user` — a user can never see, edit, or delete another user's transactions or budgets.

## Related Repositories

- **Backend (this repo):** https://github.com/Mehedisohel/Unibudget_backend
- **Frontend:** https://github.com/Intesar360/Unibudget

## Contributors

- **Intesar Hossain** — Frontend (Flutter app)
- **Mohammad Mehedi Sohel** — Backend (Django REST API)
