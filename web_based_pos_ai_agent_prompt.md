# AI Agent Prompt: Web-Based POS System MVP

Build a web-based Point of Sale system for small retail or grocery businesses. The system should focus on selling products, managing inventory, managing products, handling cash payments, printing receipts, managing staff roles, generating reports, and keeping basic security and audit records.

The system should be designed as an MVP, but the structure should allow future improvements such as digital payments, advanced invoices, multi-branch support, and e-commerce integration. For now, only include the core features described below.

---

## 1. Sales and Checkout

Create a sales and checkout module that allows cashiers to process customer purchases quickly and accurately.

The checkout screen should allow the cashier to search for products by product name, SKU, or barcode. It should also support barcode scanning so that when a product barcode is scanned, the product is automatically added to the cart if it exists in the system.

The cart should allow the cashier to:

- Add products
- Remove products
- Change product quantity
- View item price
- View subtotal
- Apply discounts
- Calculate taxes
- View the final total
- Enter the amount of cash received
- Automatically calculate customer change

The system should support discounts. Discounts may be applied either to a specific item or to the overall sale. Discounts can be fixed amount discounts or percentage-based discounts.

The system should support taxes. Taxes should be calculated during checkout and displayed clearly before the sale is completed.

The system should support cash payment only for the initial version. Other payment methods such as card, e-wallet, QR payment, or online payment should not be included yet, but the system should be designed conceptually so they can be added in the future.

After a sale is completed, the system should:

- Save the sale record
- Save all items included in the sale
- Deduct sold quantities from inventory
- Record the cashier who processed the sale
- Generate a printed receipt
- Allow the receipt to be reprinted if needed

The checkout should prevent selling products that do not have enough available stock, unless a user with proper permission allows it.

---

## 2. Product Lookup Using Open Food Facts

The system should support product lookup using the Open Food Facts API for food products.

When a user scans or enters a barcode, the system should first check if the product already exists in the local product database.

If the product exists locally, the system should use the local product information.

If the product does not exist locally, the system should attempt to look up the product using the Open Food Facts API.

If the product is found from Open Food Facts, the system should auto-fill available product information such as:

- Product name
- Brand
- Barcode
- Product image
- Quantity or package size, if available
- Category, if available

The user should still be able to review and edit the product information before saving it.

If the product does not exist locally and cannot be found using the Open Food Facts API, the system should allow the user to manually encode the product details.

The Open Food Facts lookup should mainly be used during product creation or product stocking, not during actual checkout, so that checkout remains fast and reliable.

---

## 3. Inventory Management

Create an inventory management module that tracks product stock accurately.

The system should automatically reduce inventory after every completed sale.

The system should increase inventory when new stock is added.

The system should support stock counting so users can compare actual physical stock with recorded system stock.

The system should support product variants if needed. For example, products may have different sizes, flavors, packaging types, or units.

The system should alert users when a product stock level is low. Each product should have a reorder level or low-stock threshold. When stock reaches or goes below this threshold, the product should appear in a low-stock alert list.

The system should keep a record of inventory movements. Every stock change should be traceable. Inventory movement records should include actions such as:

- Stock added
- Stock deducted because of sale
- Stock returned because of refund
- Manual adjustment
- Stock count correction
- Damaged item
- Expired item

Inventory should not simply change without a record. Every increase or decrease should have a clear reason.

---

## 4. Product Management

Create a product management module where authorized users can add, edit, view, search, categorize, and manage products.

Each product should be able to include:

- Product name
- SKU
- Barcode
- Category
- Brand
- Product image
- Unit type
- Selling price
- Cost price
- Tax setting
- Reorder level
- Current stock quantity
- Product status, such as active or inactive

Users should be able to manually create products.

Users should be able to scan a barcode during product creation or product stocking.

When a barcode is scanned, the system should:

- Check if the product already exists in the system
- If it exists, show the existing product details
- If it does not exist, search Open Food Facts
- If found in Open Food Facts, auto-fill available product details
- If not found, allow manual product entry

Users should be able to edit product details such as name, category, price, cost, barcode, image, unit type, and reorder level.

The system should allow products to be categorized for easier searching and reporting.

The system should support bundled items or product modifiers as a future-friendly concept, but advanced bundle behavior does not need to be fully implemented in the first version unless necessary.

---

## 5. Refunds

Create a refund feature that allows authorized users to process product returns.

The user should be able to search for a previous sale using a receipt number, sale number, date, or cashier.

When a sale is found, the system should display the items included in the sale.

The user should be able to select which item or items to refund.

The system should support full refunds and partial refunds.

When a refund is completed, the system should:

- Save the refund record
- Save the refunded items
- Record the user who processed the refund
- Update inventory if the returned item is still sellable
- Print a refund receipt
- Add the refund to the sales and reporting records
- Add the refund action to the audit log

The system should prevent refunding more quantity than was originally sold.

---

## 6. User and Staff Management

Create a user and staff management module with role-based access.

The system should support these roles:

### Super Admin

The super admin is intended for the developer or system owner. This role has the highest level of access and can manage the entire system.

### Admin

The admin is usually the business owner or main store administrator. This role can manage users, products, inventory, reports, and store settings.

### Manager

The manager can manage products, inventory, cashier activity, stock counts, refunds, and reports, depending on permissions.

### Cashier

The cashier can process sales, scan products, apply allowed discounts, accept cash payments, and print receipts. Refund access may be limited or require manager approval.

### Inventory Staff

Inventory staff can manage stock-in, stock counts, product stocking, and inventory adjustments, but should not have full access to sales reports or system settings unless allowed.

The system should track cashier activity, including:

- Sales processed
- Refunds processed
- Discounts applied
- Receipts printed or reprinted
- Shift activity, if applicable

The system should support staff performance reporting, especially cashier sales performance.

---

## 7. Cash Payment Processing

The system should only support cash payments in the initial version.

During checkout, the cashier should enter the cash amount received from the customer.

The system should calculate the change automatically.

The system should prevent completion of the sale if the cash received is less than the total amount due.

The completed sale should clearly record:

- Total amount due
- Cash received
- Change given
- Cashier
- Date and time of transaction

The system should be structured conceptually so that other payment methods can be added in the future, but they should not be included in the first version.

---

## 8. Printed Receipts

Create a receipt feature that supports printed receipts only for the initial version.

After every completed sale, the system should generate a receipt that can be printed.

The receipt should include:

- Store name
- Store address or contact details, if available
- Receipt number
- Date and time
- Cashier name
- List of purchased items
- Quantity per item
- Unit price
- Discount, if any
- Tax, if any
- Subtotal
- Total amount
- Cash received
- Change given
- Thank-you message

The system should allow authorized users to reprint receipts.

Receipt reprinting should be recorded in the audit log.

For refunds, the system should generate a refund receipt showing:

- Original receipt number
- Refunded items
- Refunded quantity
- Refund amount
- Date and time
- Staff member who processed the refund

---

## 9. Reporting and Analytics

Create a reporting and analytics module that helps business owners understand store performance.

The system should include the following reports:

### Daily Sales Report

Shows total sales for a selected day, including gross sales, discounts, taxes, refunds, and net sales.

### Cashier Sales Report

Shows sales processed by each cashier, including number of transactions, total sales amount, discounts applied, and refunds handled.

### Best-Selling Products Report

Shows products ranked by quantity sold and total revenue.

### Inventory Movement Report

Shows all stock movements, including stock added, sold, refunded, adjusted, damaged, or expired.

### Low Stock Report

Shows products that are at or below their reorder level.

### Profit Report

Shows estimated profit by comparing selling price and cost price. The system should track product cost at the time of sale so profit reports remain accurate even if product costs change later.

### Refund Report

Shows all refunds within a selected period, including refunded products, refund amount, cashier or staff member, and reason if provided.

### Cash Flow Report

Shows expected cash collected from sales, cash refunded, and net cash amount for a selected day or period.

Reports should allow filtering by date range. Some reports should allow filtering by cashier, product, category, or transaction type.

---

## 10. Security and Authentication

The system should include user login and authentication.

Only registered users should be able to access the system.

Users should only access features allowed by their role and permissions.

Sensitive actions should require proper authorization. Examples include:

- Changing product prices
- Adjusting stock manually
- Processing refunds
- Managing users
- Viewing profit reports
- Reprinting receipts
- Changing tax settings

The system should have basic account security, including secure login, logout, and protected pages.

---

## 11. Audit Logs

Create an audit log feature to track important user actions.

The audit log should record key activities such as:

- User login
- Product created
- Product edited
- Product price changed
- Product deleted or deactivated
- Stock added
- Stock adjusted
- Sale completed
- Refund processed
- Receipt reprinted
- User role changed
- Settings changed

Each audit log entry should include:

- User who performed the action
- Action performed
- Date and time
- Related record, if applicable
- Previous value, if applicable
- New value, if applicable

Audit logs should be viewable only by authorized users such as super admin, admin, or manager.

---

## 12. Dashboard

Create a simple dashboard for authorized users.

The dashboard should show a quick overview of important business information, such as:

- Today’s total sales
- Today’s number of transactions
- Today’s refunds
- Low-stock product count
- Best-selling products
- Recent sales
- Recent inventory movements
- Cashier performance summary

The dashboard should be simple, clear, and focused on daily store operations.

---

## 13. Core System Behavior

The system should prioritize speed, accuracy, and ease of use.

Checkout should be fast and simple for cashiers.

Inventory should update automatically when sales and refunds happen.

Product stocking should be easy through barcode scanning and Open Food Facts lookup.

The system should always use the local product database as the main source of truth.

Open Food Facts should only help fill product details when adding or stocking products.

All important business actions should be traceable through audit logs.

The system should be suitable for a small store, grocery, convenience store, or food retail business.

---

## Features Not Included in the First Version

Do not include advanced features in the first version, such as:

- Online payments
- Card payments
- E-wallet payments
- Multi-branch support
- E-commerce integration
- Supplier purchase order automation
- Customer loyalty program
- Mobile app
- Delivery management
- Accounting integration

---

## MVP Focus

Focus only on the MVP core features:

- Sales and checkout
- Cash payment
- Product lookup and barcode scanning
- Open Food Facts product lookup
- Product management
- Inventory management
- Refunds
- Printed receipts
- User and role management
- Reports and analytics
- Security
- Audit logs
- Dashboard

The final system should feel like a complete basic POS system that can be used in a real small retail environment.
