# Test Cases — Checkout Flow

| Test ID | Title | Preconditions | Steps | Test Data | Expected Result | Actual Result | Status |
|---------|-------|---------------|-------|-----------|------------------|----------------|--------|
| TC-09 | Add single item to cart | Logged in as standard_user | 1. Click "Add to Cart" on any product 2. Open cart icon | N/A | Item appears in cart, cart count updates to 1 | | Pending |
| TC-10 | Remove item from cart | Item already in cart | 1. Open cart 2. Click "Remove" on item | N/A | Item is removed, cart count updates to 0 | | Pending |
| TC-11 | Checkout with valid info | Item in cart | 1. Click Checkout 2. Enter first name, last name, zip 3. Click Continue | John / Doe / 12345 | User proceeds to order overview page | | Pending |
| TC-12 | Checkout with missing info | Item in cart | 1. Click Checkout 2. Leave fields blank 3. Click Continue | (blank) | Validation error shown, e.g. "First Name is required" | | Pending |
| TC-13 | Complete an order | On order overview page | 1. Click Finish | N/A | Confirmation message: "Thank you for your order!" | | Pending |
| TC-14 | Cart persists after navigation | Item in cart | 1. Add item to cart 2. Navigate to a different page 3. Return to products page | N/A | Cart still shows the item, count unchanged | | Pending |

## Notes
- "Actual Result" and "Status" columns should be filled in during execution.
