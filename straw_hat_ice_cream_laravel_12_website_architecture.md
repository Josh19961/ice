# Straw Hat Ice Cream Delivery Platform

This document defines a **clean, scalable structure** for your Laravel 12 + Livewire + Flux + Tailwind application, covering **database design, UX flows, permissions, and booking logic** based on your requirements.

---

## 1. High-Level Website Structure

### Public (No Authentication Required)
- Landing Page
- Product Overview
- Booking Wizard (Multi-step)
- Order Tracking Page (Tracking Number)

### Authenticated Users
- User Dashboard (Orders)
- Order View (via dashboard or tracking number)

### Admin / Moderator
- Admin Dashboard
- Product Management
- Order Management
- Payments Management
- Discounts Management
- User & Role Management (Admin only)

---

## 2. Database Design (Core Tables)

### users
- id
- name
- email
- password

---

### products
(Represents the **tube size / package**)
- id
- name (e.g. "6 Gallon Ice Cream Tube")
- description
- is_active

---

### flavor_options
(Controls single / double flavored logic)
- id
- product_id
- name (Single Flavored / Double Flavored)
- max_flavors (1 or 2)
- cost_price
- sell_price
- is_active

---

### flavors
- id
- name
- cost_price
- sell_price
- is_active

---

### add_ons
- id
- name
- cost_price
- sell_price
- is_active

---

### orders
- id
- tracking_number (unique)
- user_id (nullable)
- flavor_option_id
- receiver_name
- contact_number
- delivery_date
- delivery_time
- address
- latitude
- longitude
- delivery_fee
- status (pending, confirmed, delivered, done)
- payment_status (unpaid, partial, paid)
- total_amount
- created_at

---

### order_flavors (pivot)
- id
- order_id
- flavor_id

---

### order_add_ons (pivot)
- id
- order_id
- add_on_id
- quantity

---

### payments
- id
- order_id
- method (cash, gcash, maya)
- amount
- reference_no (nullable)
- created_at

---

### discounts
- id
- name
- amount
- expires_at (nullable)
- is_active

---

### order_discounts (pivot)
- id
- order_id
- discount_id

---

## 3. Booking Wizard UX (Livewire Multi-Step)

### Step 1 – Product Selection

**Fields**
- Flavor Option (radio)
- Flavors (checkbox, max based on option)
- Add-ons (checkbox + quantity)

**Live Calculation Panel (Sticky Sidebar)**
- Base price
- Flavor surcharges
- Add-ons
- Delivery fee (placeholder)
- Total

**Validation**
- Enforce strict max flavor selection

---

### Step 2 – Customer & Delivery Details

**Fields with UX Notes**
- Receiver Name
  - Subtext: "Who will receive the order?"

- Contact Number
  - Regex: `^09\d{9}$`
  - Subtext: "Who should we contact upon delivery?"

- Delivery Date & Time
  - Disable past dates/times

- Address
  - Landmark, Street, City

- Map Picker (OpenStreetMap)
  - Get lat/lng
  - Calculate delivery fee: `distance_km × PHP 20`

---

### Step 3 – Confirmation

- Full order summary
- Pricing breakdown
- Generated tracking number
- CTA: Submit Order

Redirect → Order View Page

---

## 4. Order Tracking (Public UX)

### Tracking Page
- Input: Tracking Number
- CTA: Track Order

### Order View
- Order details
- Status badge
- Payment status badge
- Payment history
- Discounts applied

Anonymous orders accessible **only via tracking number**

---

## 5. Roles & Permissions (Spatie)

### Roles
- Admin
- Moderator
- User

### Permissions Matrix
| Action | Admin | Moderator | User |
|------|------|-----------|------|
| Manage products | ✅ | ❌ | ❌ |
| Manage discounts | ✅ | ❌ | ❌ |
| Create orders | ✅ | ✅ | ✅ |
| Edit orders | ✅ | ✅ | ❌ |
| Manage payments | ✅ | ✅ | ❌ |
| View all orders | ✅ | ✅ | ❌ |

---

## 6. Dashboards UX

### User Dashboard
- My Orders
- Track Order

### Moderator Dashboard
- Orders List
- Add/Edit Orders
- Add Payments

### Admin Dashboard
- Products
- Flavors
- Add-ons
- Discounts
- Orders
- Users & Roles

---

## 7. Payment UX

### Payment Form
- Payment Method (Cash, GCash, Maya)
- Amount
- Reference No (GCash/Maya)

Supports **multiple partial payments**

---

## 8. Discount UX

### Discount Management (Admin)
- Name
- Amount
- Expiration (optional)
- Active toggle

### Apply Discount (Order)
- Select multiple discounts
- Auto-calculate final total

---

## 9. Payment Status Logic (Front-End)

Remaining Balance =
`Order Total - Discounts Total - Payments Total`

- If balance == Order Total → unpaid
- If balance > 0 → partial
- If balance == 0 → paid

---

## 10. Livewire Component Structure

- BookingWizard
  - StepProduct
  - StepDetails
  - StepConfirm

- OrderView
- OrderTracking
- Admin\Orders
- Admin\Payments
- Admin\Discounts

---

## Final Notes

This structure follows **DDD-style separation**, keeps Livewire components manageable, and supports **anonymous + authenticated workflows** cleanly.

If you want next:
- Laravel migrations
- Livewire component code
- Pricing service class
- Map + distance calculation

Tell me which layer to implement first.

