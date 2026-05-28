# Sprint 02 - Customer List Operational

> Authoritative contract for this sprint. Every agent must read this file (Layer 2) plus the baseline files (Layer 1).

## 1. Sprint Goal

Replace the Customer placeholder list page with a real list view that shows every saved Customer from the database in a paginated table. The existing `customers/templates/customers/customer_list.html` template (created in Sprint 1.1) must be wired up. Clicking a customer code opens that customer's edit form. The "+ New" button still opens the Customer create form. The "Close" button still returns to the landing page. No other Sprint 1 behavior is changed.

## 2. Entity Contract

No entity model changes. Sprint 02 only adds a list view backed by the existing `Customer` model from Sprint 1.

The `Customer` model from `customers/models.py` already declares:

| Field | Type | Constraints | Notes |
|---|---|---|---|
| code | CharField(max_length=32) | unique, required | display code shown in UI |
| name | CharField(max_length=200) | required | |
| email | EmailField | optional | |
| phone | CharField(max_length=40) | optional | |
| updated_at | DateTimeField(auto_now=True) | auto | |

(Other address/notes fields exist but are not displayed in the list.)

### 2.1 Form layout density

Not applicable for Sprint 02 (no form is added or modified).

### 2.2 List view page size

- `customer` list page size: **50**

## 3. File Bundle

### bundle_customer_list_view

- `customers/views.py` - replace `list_placeholder` with a real `customer_list` view that paginates 50 per page. Keep all other view functions (`customer_create`, `customer_edit`, `customer_delete`) untouched.
- `customers/urls.py` - point the empty path `''` to the new `customer_list` view (still named `list`). Keep all other URL entries untouched.
- `customers/tests.py` - replace the `test_customer_list_placeholder_renders` style test with a real list-view test (see Section 5). Keep all other tests untouched. Do not remove the asterisk test.

Do NOT touch:
- `customers/templates/customers/customer_list.html` (already correct).
- `customers/models.py`.
- `customers/forms.py`.
- `customers/admin.py`.
- Any file outside the `customers/` app.

## 4. Acceptance Criteria

1. When the user opens `http://127.0.0.1:8000/customers/`, the page returns HTTP 200 and renders the existing `customers/customer_list.html` template (not the placeholder).
2. When at least one Customer exists in the database, the table on `/customers/` contains a row for that customer showing its `code`, `name`, `email`, and `phone`.
3. When no Customers exist, the page shows the message "No customers yet." (matching the existing template's `{% empty %}` block).
4. Clicking a customer's `code` link navigates to `/customers/<id>/edit/` and the customer's data appears in the form.
5. The "+ New" button on `/customers/` opens `/customers/new/` with HTTP 200.
6. The "Close" button on `/customers/` returns to `/`.
7. The Sprint 1 Customer create and edit flows still work unchanged (create + save shows "Saving... Save successful").
8. `python manage.py check` exits 0.
9. `python manage.py test` exits 0 with all tests passing.
10. The page contains only ASCII / Latin characters (no Thai characters introduced).

## 5. Test Cases

Concrete assertions the architect declares in `test_cases` and the coder implements in `tests.py`:

1. `test_customer_list_renders_real_view` - `GET /customers/` returns 200 AND response content contains `Code` and `Name` column headers.
2. `test_customer_list_shows_saved_customer` - After creating a Customer with code `CUST-001` and name `Acme Co.`, `GET /customers/` returns 200 AND response content contains both `CUST-001` and `Acme Co.`.
3. `test_customer_list_empty_state` - With no customers in the database, `GET /customers/` returns 200 AND response content contains `No customers yet.`.
4. `test_customer_list_edit_link_present` - After creating a Customer with id known, `GET /customers/` returns content containing `/customers/<id>/edit/`.
5. `test_customer_create_still_works` - `GET /customers/new/` returns 200. `POST /customers/new/` with valid Code and Name redirects (302) and the new Customer is in the database.

Keep these existing tests passing unchanged:
- `test_customer_form_required_asterisks` (Sprint 1.1 contract).
- `test_navbar_has_master_dropdown` / `test_navbar_has_transactions_dropdown`.
- `test_no_thai_rendered_pages`.

## 6. Click-Path Test (Manual)

1. Open `http://127.0.0.1:8000/`.
2. From the navbar, click "Master" -> "Customer". The URL becomes `/customers/` and the list view is shown (not the placeholder).
3. Click "+ New". The URL becomes `/customers/new/`. Fill in `Code = CUST-001`, `Name = Acme Co.`. Click "Save". The flash message "Saving... Save successful" appears.
4. From the navbar, click "Master" -> "Customer" again. The new `CUST-001` row appears in the table.
5. Click the `CUST-001` link. The edit form opens pre-filled.
6. From the edit form, click "Close". The user returns to `/customers/`.
7. From the list, click "Close". The user returns to `/`.

## 7. Smoke Run

```text
python manage.py check
python manage.py makemigrations
python manage.py migrate
python manage.py test
```

HTTP GETs that must return 200:

- `/`
- `/customers/`
- `/customers/new/`
- `/products/`
- `/products/new/`
- `/invoices/`
- `/invoices/new/`

## 8. Definition of Done

- [ ] All acceptance criteria observable.
- [ ] All test cases pass via `python manage.py test`.
- [ ] Smoke run commands all exit 0.
- [ ] Smoke HTTP GETs all return 200.
- [ ] Logic Tester PASS for every file in `bundle_customer_list_view`.
- [ ] UI Auditor PASS (no template changes, so vacuously PASS, but the auditor must still see the bundle and confirm).
- [ ] Manual click-path test succeeds in the developer's browser.

## 9. Out of Scope (Explicit)

- Server-side search, sort, or filter on the list (Sprint 03 may add).
- Editing the existing `customer_list.html` template.
- Adding new Customer fields.
- Touching Product or Invoice modules.
- Authentication or permissions.
- AJAX or JavaScript-driven row updates.

## 10. Notes for Future Sprints

- Sprint 03 will add similar real list views for Product and Invoice. Aim for a shared list-view module if Sprint 03 confirms the pattern repeats.
- The pagination control inside `customer_list.html` is not currently rendered. Sprint 03 or later may add a `<nav>` block for page navigation if customer counts grow.
