# Sprint 03 - Product Master Module

> Authoritative contract for Sprint 03. Implements the Product master entity end to end (model, form, list, CRUD).

## 1. Sprint Goal

Implement a fully working Product master module. Users can create, list, edit, and delete Products. The module replaces the existing static placeholder pages at `/products/` and `/products/new/`. The look-and-feel matches the Customer module from Sprints 1, 1.1, and 2.

## 2. Entity Contract

| Field | Type | Constraints | Notes |
|---|---|---|---|
| code | CharField(max_length=32) | unique, required | display code shown in UI (e.g., P-A4-80G) |
| name | CharField(max_length=200) | required | |
| description | TextField | optional | |
| unit_price | DecimalField(max_digits=12, decimal_places=2) | required, default 0 | |
| unit | CharField(max_length=20) | optional | e.g., Ream, Piece, Box |
| updated_at | DateTimeField(auto_now=True) | auto | |

- `__str__` format: `f"{self.code} - {self.name}"`
- `Meta.ordering = ["code"]`
- Form density: 2 columns

## 3. File Bundle

### bundle_products_app

- `products/__init__.py`
- `products/apps.py`
- `products/models.py`
- `products/forms.py`
- `products/views.py` — `product_list`, `product_create`, `product_edit`, `product_delete`
- `products/urls.py` — namespace `products`, names `list`, `create`, `edit`, `delete`
- `products/admin.py`
- `products/tests.py`
- `products/templates/products/product_list.html`
- `products/templates/products/product_form.html`

### bundle_skeleton_edits

- `erp_invoice/settings.py` — add `'products'` to INSTALLED_APPS
- `erp_invoice/urls.py` — replace product placeholder routes with `include('products.urls')`
- `templates/base.html` — Master dropdown's Product link points to `products:list`

## 4. Acceptance Criteria

1. `GET /products/` returns 200 and renders a paginated table of Products.
2. `GET /products/new/` returns 200 and shows an empty form with `Code`, `Name`, `Description`, `Unit Price`, `Unit`.
3. `POST /products/new/` with valid data redirects (302) to `/products/<id>/edit/` and saves the record.
4. Code is unique. POST with duplicate code re-renders the form with `invalid-feedback` and `count == 1`.
5. `GET /products/<id>/edit/` returns 200 and pre-fills the form.
6. `POST /products/<id>/edit/` with modifications updates the record and shows "Saving... Save successful".
7. `POST /products/<id>/delete/` returns 302 and removes the record.
8. `GET /products/<id>/delete/` returns 405.
9. `python manage.py check` exits 0. `python manage.py test` exits 0.
10. No Thai characters in any rendered page or generated file.

## 5. Test Cases

In `products/tests.py`:

- `test_product_model_fields`
- `test_product_list_renders`
- `test_product_list_shows_saved_product`
- `test_product_list_empty_state`
- `test_product_list_edit_link_present`
- `test_product_list_close_button_returns_to_landing`
- `test_product_form_renders_all_fields`
- `test_product_form_required_asterisks` (Code and Name)
- `test_product_form_has_close_button`
- `test_product_create_valid_redirects_to_edit`
- `test_product_create_save_flash_in_messages`
- `test_product_create_invalid_re_renders`
- `test_product_code_uniqueness`
- `test_product_edit_loads_existing`
- `test_product_edit_save_persists`
- `test_product_edit_form_has_delete_button`
- `test_product_delete_removes_record`
- `test_product_delete_get_returns_405`
- `test_no_thai_rendered_pages` (already in customers/tests.py — products may add its own)

## 6. Definition of Done

- All 28 existing customers tests still pass.
- All new product tests pass.
- Sprint 1/1.1/2 behavior unchanged.
- Placeholders products_list.html, products_form.html no longer referenced.
