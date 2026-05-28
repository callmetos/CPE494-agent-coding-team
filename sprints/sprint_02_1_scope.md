# Sprint 02.1 - Fix Customer List Context Variable

> Sprint 02.1 is a narrow defect-fix sprint. It does not add features. It fixes a context-name mismatch found after Sprint 02 artifacts were transferred into the Django app repository.

## 1. Sprint Goal

Make the Sprint 02 Customer list page actually render saved customer rows. The Sprint 02 view function passed the paginated queryset under the context key `'customers'`, but the existing `customers/templates/customers/customer_list.html` template iterates over `object_list`. The fix is to change the context key in the view to `object_list` so the template's existing loop works. The template is not edited.

## 2. What Was Tried

The developer ran:

```text
python manage.py test
```

Django reported:

```text
Found 28 test(s).
FAILED (failures=2)
```

The two failing tests were:

- `test_customer_list_shows_saved_customer` - response did NOT contain `CUST-001` and `Acme Co.` even though a Customer with those values was created in the test setUp.
- `test_customer_list_edit_link_present` - response did NOT contain `/customers/1/edit/`.

The developer also opened the page in the browser and saw:

```text
GET http://127.0.0.1:8000/customers/
```

The list rendered the header row (`Code`, `Name`, `Email`, `Phone`) and the empty-state cell ("No customers yet.") even after creating a customer through the form.

## 3. Defect 1 - Context Key Mismatch

### 3.1 Observed Behavior

The current `customers/views.py` contains:

```python
def customer_list(request):
    customer_list = Customer.objects.all().order_by('code')
    paginator = Paginator(customer_list, 50)
    page_number = request.GET.get('page')
    page_obj = paginator.get_page(page_number)
    context = {
        'customers': page_obj,
    }
    return render(request, 'customers/customer_list.html', context)
```

The current `customers/templates/customers/customer_list.html` contains (DO NOT EDIT):

```django
{% for customer in object_list %}
    <tr>
        <td><a href="{% url 'customers:edit' customer.id %}">{{ customer.code }}</a></td>
        ...
    </tr>
{% empty %}
    <tr><td colspan="5" class="text-center">No customers yet.</td></tr>
{% endfor %}
```

The template iterates over `object_list`, but the view passes the page under the key `customers`. The `for` loop sees no key named `object_list`, so the loop body is skipped and only the `{% empty %}` cell renders.

### 3.2 Expected Behavior

After the fix, when at least one Customer exists, `GET /customers/` must render one `<tr>` per Customer with their `code`, `name`, `email`, and `phone`, and each row's `code` cell must link to `/customers/<id>/edit/`.

When zero Customers exist, the empty-state cell "No customers yet." still renders.

### 3.3 Guidance for the Agent

The fix is in `customers/views.py` only. Change the context key from `'customers'` to `'object_list'`:

```python
context = {
    'object_list': page_obj,
}
```

Do NOT edit the template. Do NOT rename internal local variables unless needed to avoid shadowing the builtin `list`.

Do NOT change any other view function (`customer_create`, `customer_edit`, `customer_delete`) and do NOT change `customers/urls.py` or `customers/tests.py`.

## 4. File Bundle

### bundle_customer_list_fix

- `customers/views.py` - change the context key in `customer_list` to `'object_list'`. Keep everything else identical to the Sprint 02 output.

Do NOT touch:
- `customers/templates/customers/customer_list.html`.
- `customers/urls.py`.
- `customers/tests.py`.
- `customers/models.py`, `customers/forms.py`, `customers/admin.py`.
- Any file outside `customers/`.

## 5. Acceptance Criteria

1. `python manage.py check` exits 0.
2. `python manage.py test` exits 0 with all 28 tests passing.
3. `GET /customers/` returns 200 and renders rows of saved Customers when any exist.
4. `GET /customers/` shows "No customers yet." when none exist.
5. Sprint 02 pagination (50 per page) behavior is preserved.
6. No new test files are added.
7. No model field or migration change.
8. No Thai characters are introduced.

## 6. Test Cases

Reuse the existing 28 tests from Sprint 02. After the fix, these specific tests must pass:

- `test_customer_list_renders_real_view`
- `test_customer_list_shows_saved_customer`
- `test_customer_list_empty_state`
- `test_customer_list_edit_link_present`
- `test_customer_list_close_button_returns_to_landing`

## 7. Smoke Run

```text
python manage.py check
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

Sprint 02.1 is done when:

```text
python manage.py test
```

finishes with:

```text
OK
```

and all seven smoke URLs return HTTP 200.

## 9. Out of Scope

- New features.
- Template edits.
- URL changes.
- Test additions or removals.
- Renaming the view function.
