# WireSpire | Database-Driven E-Commerce System

## Project Overview

WireSpire is a database-driven e-commerce application developed
as a collaborative final project for Database Management at
New York Institute of Technology.

The application simulates a technology retail store using Java,
MySQL, and JDBC. It supports customer, employee, and administrator
accounts, each with distinct functionalities and access privileges.

The project explores relational database architecture, application
development, user authentication, authorization, and database security.

## Technologies & Tools

- Java
- MySQL
- MySQL Workbench
- JDBC (Java Database Connectivity)
- SQL
- Entity-Relationship Diagrams (ERD)
- Java PreparedStatement

## Project Objectives

- Design a relational database for an e-commerce application.
- Establish database connectivity using Java and JDBC.
- Develop user authentication and role-based access.
- Implement customer checkout and order processing.
- Utilize parameterized SQL queries to mitigate SQL injection risks.
- Maintain relational data integrity through primary and foreign keys.
- Separate customer, employee, and administrative privileges.

## Database Architecture

The relational database consists of six primary tables:

| Table | Purpose |
|-------|---------|
| customers | Stores customer account information |
| employees | Stores employee accounts and administrative privileges |
| products | Stores product information and pricing |
| orders | Stores customer order records |
| order_items | Connects orders to purchased products |
| coupons | Stores promotional discounts |

Primary and foreign keys establish relationships between
database tables, supporting data consistency and integrity.

## Application Functionality

### Customer Access

- Create an account and sign in.
- Browse available products.
- Select products and quantities.
- Apply discount coupons.
- Confirm or cancel purchases.
- Place orders.

### Employee Access

- View available products.
- View customer records.
- View customer orders.
- Create promotional coupons.

### Administrator Access

- Create employee accounts.
- Delete accounts.
- Manage elevated privileges through the is_admin field.

## Security Implementation

### User Authentication

The application includes account registration and login
functionality for customers and employees.

Following authentication, the application determines the
user's account type and directs the user to the corresponding menu.

### Role-Based Access Control

The application separates functionality into three user roles:

| Role | Access Level |
|------|--------------|
| Customer | Shopping and order placement |
| Employee | Store management functionality |
| Administrator | Administrative account management |

This structure demonstrates foundational authorization
concepts and the separation of user privileges.

### SQL Injection Mitigation

The application utilizes Java PreparedStatement objects
to separate user input from SQL commands.

Parameterized queries help mitigate SQL injection risks
by reducing the need to directly concatenate user input
into SQL statements.

### Database Integrity

Primary and foreign keys establish relationships between
customers, products, orders, coupons, and order items.

These constraints support consistent data storage,
retrieval, and relational database integrity.

## Screenshots & Project Documentation

### 1. Application Welcome Screen

Command-line interface prompting new users to register
and returning users to sign in to an existing account.

[View Application Welcome Screen](screenshots/welcome-screen.pdf)

### 2. MySQL Database Structure

MySQL Workbench displaying the six relational database
tables used to support the application.

[View Database Tables](screenshots/database-tables.pdf)

### 3. Database Data Dictionary

Documentation of the database tables, including their
primary keys, foreign keys, and functional purposes
within the application.

[View Database Data Dictionary](screenshots/database-dictionary.pdf)

### 4. Database Schema & Entity-Relationship Diagram

Visual representation of the relational database
architecture, illustrating table structures, key
constraints, and relationships between database entities.

[View Database Schema](screenshots/database-schema.pdf)

### 5. SQL Queries

SQL queries supporting application functionality and
database operations, including parameterized queries
used to help mitigate SQL injection risks.

[View SQL Queries](screenshots/sql-queries.pdf)

### 6. Java Application Workflow

Java implementation demonstrating database connectivity,
account registration, authentication, and role-based
navigation for customers, employees, and administrators.

[View Application Workflow](screenshots/program-flow.pdf)

### 7. Customer Checkout Process

Application demonstration featuring product selection,
quantity input, price calculation, coupon application,
and successful order confirmation.

[View Customer Checkout](screenshots/customer-checkout.pdf)

### 8. Employee Menu

Employee-level functionality providing options for
viewing products, orders, and customer records,
as well as creating promotional coupons.

[View Employee Menu](screenshots/employee-menu.pdf)

### 9. Administrator Menu

Java implementation of administrative functionality,
including employee account creation and account deletion.

[View Administrator Menu](screenshots/admin-menu.pdf)

## Key Findings

- Relational database architecture supports structured
  and consistent data management.
- Parameterized SQL queries help mitigate SQL injection risks.
- Separating user roles helps restrict access to
  administrative functionality.
- Primary and foreign keys support relational data integrity.
- Authentication and authorization serve distinct
  purposes in application security.
- Database security requires additional controls
  beyond basic login functionality.

## Lessons Learned

This project strengthened my understanding of relational
database design, Java application development, SQL operations,
and database security.

It also demonstrated the importance of integrating security
considerations throughout the software development process,
particularly when handling authentication, administrative
privileges, user accounts, and sensitive information.

Through this project, I developed a stronger understanding
of how application-level security and database-level controls
work together to protect information systems.

## Known Limitations

WireSpire was developed as an academic prototype rather
than a production-ready e-commerce application.

Additional development is required to strengthen credential
storage, authentication mechanisms, input validation,
and application security controls.

## Future Improvements

- Implement secure password hashing using Argon2id or bcrypt.
- Strengthen authentication and authorization controls.
- Introduce multi-factor authentication.
- Implement database audit logging.
- Improve input validation and exception handling.
- Store database credentials securely outside the source code.
- Conduct application security and vulnerability testing.
- Expand customer order and account management functionality.

## Skills Demonstrated

- Java Programming
- SQL and MySQL
- Relational Database Design
- Database Connectivity
- User Authentication
- Role-Based Access Control
- SQL Injection Mitigation
- Database Security
- Application Development
- Security Risk Assessment
- Technical Documentation
- Collaborative Software Development

## Disclaimer

This project was developed for academic and educational
purposes. WireSpire is a simulated e-commerce application
and is not intended for production use.

The future security improvements outlined in this repository
represent proposed enhancements rather than implemented features.
