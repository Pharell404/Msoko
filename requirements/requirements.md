# M-Soko requirements (baseline v0.1-req)

Status: approved for baseline v0.1-req
Approved by: YARE PHARELL (owner, fictional approver)
Date: 2026-12-10

M-Soko is a marketplace app for market traders in Kisumu. It has an Android
app, M-Pesa payments and a web admin portal. The requirements below are
assumptions for this practical.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| REQ-01 | A trader can register and create a shop profile | High |
| REQ-02 | A trader can list products with a name, price, photo and stock level | High |
| REQ-03 | A buyer can browse and search products by category and market | High |
| REQ-04 | A buyer can pay for an order with M-Pesa | High |
| REQ-05 | A trader receives a notification when an order is paid | Medium |
| REQ-06 | A trader can mark an order as ready or delivered | Medium |
| REQ-07 | An admin can approve or suspend trader accounts in the web portal | High |
| REQ-08 | An admin can view all orders and payments in the web portal | Medium |
| REQ-09 | An admin can export a monthly sales report | Low |

## Non-functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-01 | The app works on low-end Android phones (Android 8 or later) | High |
| NFR-02 | The app supports English and Kiswahili | Medium |
| NFR-03 | Every payment is recorded and can be traced for audit | High |
| NFR-04 | The app is released within six months of project start | High |

## Out of scope for v0.1

- Delivery tracking
- Payment methods other than M-Pesa

|REQ-10| A buyer can view their past orders |Medium|