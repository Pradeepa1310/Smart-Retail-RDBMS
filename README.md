# Smart-Retail-RDBMS
# FreshMart – Retail Store Management System

## About the Project

FreshMart is a simple Retail Store Management System designed to manage the daily activities of a supermarket. The project focuses on storing and managing product, stock, supplier, customer, employee, billing and sales information.

The system uses a MySQL database to organize store information and reduce manual record-keeping.

## Project Objectives

- Manage product details and prices.
- Maintain product categories.
- Store supplier and customer information.
- Manage employee details.
- Track available stock quantities.
- Maintain billing and sales records.
- Record payment details.
- Generate basic sales reports.

## Main Features

1. **Product Management** – Add, view and update product details.
2. **Category Management** – Organize products into different categories.
3. **Supplier Management** – Maintain supplier information.
4. **Customer Management** – Store customer details and purchase history.
5. **Employee Management** – Maintain employee records and roles.
6. **Stock Management** – Track product availability and stock updates.
7. **Billing Management** – Create customer bills and calculate totals.
8. **Payment Management** – Record cash, card and UPI payments.
9. **Sales Reports** – View daily and monthly sales information.

## Database Tables

The project is planned with the following 10 main MySQL tables:

| Table Name | Description |
|---|---|
| Products | Stores product details and prices |
| Categories | Stores product categories |
| Suppliers | Stores supplier information |
| Customers | Stores customer details |
| Employees | Stores employee information |
| Sales | Stores bill and sales details |
| Sale_Items | Stores products included in each sale |
| Payments | Stores payment information |
| Stock | Maintains available product quantities |
| Audit_History | Records important system activities |

## Technologies Used

- **Database:** MySQL
- **Database Language:** SQL

## Project Structure

```text
FreshMart/
│
├── README.md
├── database/
│   └── freshmart.sql
│
└── documentation/
    └── SRS_Document.pdf
```

*Note: The folder structure is a suggested structure. Update it based on your actual project files.*

## Business Rules

- Every product must have a unique barcode.
- Product prices must be greater than zero.
- Products must be available in stock before billing.
- Every bill must have a unique bill number.
- Stock quantity must not become negative.
- Payment must be confirmed before completing a sale.
- Only authorized users can change product prices.

## Expected Outcome

The FreshMart Retail Store Management System aims to make store management easier by organizing product, stock, customer, supplier and sales information in a centralized database.

It helps reduce manual work, improve data accuracy and maintain organized store records.

## Future Enhancements

- Develop a user-friendly web interface.
- Add barcode scanning for faster billing.
- Integrate online payment services.
- Add invoice generation and printing.
- Develop advanced sales analysis and reports.
- Add automatic low-stock notifications.

## Project Type

Academic Mini Project – Database Management System

## Conclusion

FreshMart is a simple retail store database project developed to understand how database management concepts can be used in a real-world business environment. It demonstrates the use of MySQL for storing, managing and retrieving supermarket information.
