# MiniERP
# 01. System Understanding

## 1. Project Overview

**Description:**

MiniERP is a business management system designed for small trading and distribution companies. The system centralizes core business operations, including product management, inventory, purchasing, sales, partner management, and financial tracking.

## 2. Target Users

- Business Owner
- Manager
- Sales Staff
- Warehouse Staff
- Accountant

## 3. Core Modules
```mermaid
flowchart LR
  %% --- BÊN TRÁI (4 modules) ---
  subgraph IAM [Identity & Access Management]
    direction RL
    Auth[Authentication] --> AuthSub[Register / Login / Logout]
    UserM[User Management] --> UserSub[Employee Accounts / User Profile]
    Authz[Authorization] --> AuthzSub[Roles / Permissions / Access Control]
  end

  subgraph PROD [Product Management]
    direction RL
    Prod[Product] --> ProdSub[Create / Update / SKU Management]
    Cat[Category]
    Uom[Unit of Measurement]
    Price[Pricing]
  end

  subgraph INV [Inventory Management]
    direction RL
    Wh[Warehouse] --> WhSub[Create / Update Warehouse]
    Stock[Stock Management] --> StockSub[Stock In / Stock Out / Stock Transfer]
    MoveHist[Stock Movement History]
    LowStock[Low Stock Alert]
  end

  subgraph PART [Partner Management]
    direction RL
    Cust[Customer] --> CustSub[Customer Information / History]
    Supp[Supplier] --> SuppSub[Supplier Information / History]
  end

  %% --- TRUNG TÂM ---
  Root((MiniERP))

  %% --- BÊN PHẢI (3 modules) ---
  subgraph ORD [Order Management]
    direction LR
    Sales[Sales] --> SalesSub[Sales Order / Confirmation / Delivery]
    Proc[Procurement] --> ProcSub[Purchase Order / Confirmation / Goods Receipt]
    OrdTrack[Order Status Tracking]
  end

  subgraph FIN [Finance Management]
    direction LR
    AR[Accounts Receivable] --> ARSub[Outstanding Debt / Partial Payment]
    AP[Accounts Payable] --> APSub[Supplier Debt / Partial Payment]
    Pay[Payment Management] --> PaySub[Incoming / Outgoing / Payment History]
  end

  subgraph RPT [Reporting & Dashboard]
    direction LR
    Rpts[Reports] --> RptSub[Sales / Purchase / Inventory / Receivables / Payables]
    Dash[Business Overview]
  end

  %% --- KẾT NỐI 2 BÊN ---
  IAM --- Root
  PROD --- Root
  INV --- Root
  PART --- Root

  Root --- ORD
  Root --- FIN
  Root --- RPT
```
## 4. Core Business Workflows

### 4.1 Procurement
Create Purchase Order → Confirm Order → Receive Goods → Update Inventory → Record Payables.

### 4.2 Sales
Create Sales Order → Check Inventory → Confirm Order → Deliver Goods → Update Inventory → Record Receivables.

### 4.3 Payment
Review Outstanding Debt → Record Payment → Allocate Payment → Update Outstanding Balance.

## 5. MVP Scope

The MVP focuses on the essential operations of a small trading and distribution business:

- User authentication and authorization.
- Product and partner management.
- Inventory management.
- Purchase and sales order management.
- Basic receivables and payables.
- Basic business dashboard.

## 6. Out of Scope

- Manufacturing management.
- Human resource and payroll management.
- Tax accounting.
- Bank integrations.
- AI-based forecasting.
- Mobile applications.
