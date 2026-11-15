# Project Charter

**Project Name:** eCommerceSite-PHP  
**Team Name:** NextGenZ  
**Project Type:** Web-Based E-Commerce System  
**Project Category:** Software Development  
**Technology Stack:** PHP, MySQL / MariaDB, JavaScript, Bootstrap  
**Project Start Date:** May 2026  
**Target Completion:** November 2026  
**Document Status:** Project Charter  
**Last Updated:** November 2026

---

# 1. Project Overview

## 1.1 Project Background

eCommerceSite-PHP is a web-based eCommerce platform designed to provide customers with a convenient and efficient online shopping experience.

The system allows customers to browse products, search for items, manage shopping carts, place orders, and complete payments through integrated payment methods.

The platform also provides an administrative dashboard that enables administrators to manage products, categories, customers, orders, payments, and sales reports.

The project aims to develop a reliable, responsive, secure, and user-friendly online shopping platform using PHP and MySQL / MariaDB.

## 1.2 Project Purpose

The primary purpose of this project is to develop a complete eCommerce website that simplifies online shopping and improves business operations.

The system aims to:

- Provide an easy-to-use online shopping platform.
- Automate product and inventory management.
- Simplify order processing and payment verification.
- Support multiple currencies (USD and KHR).
- Integrate Cambodia's Bakong KHQR payment system.
- Provide administrators with centralized business management tools.
- Improve customer experience through responsive design.

---

# 2. Project Objectives

The main objectives of eCommerceSite-PHP are:

1. Develop a responsive and user-friendly eCommerce website.
2. Implement secure customer registration and login functionality.
3. Build product catalog and category management.
4. Implement shopping cart and checkout functionality.
5. Integrate Bakong KHQR payment verification.
6. Support multiple payment methods.
7. Develop customer order history and order tracking.
8. Implement an administration dashboard.
9. Provide sales reports and analytics.
10. Ensure database integrity and application security.

## 2.1 Success Criteria

| Objective | Success Criteria |
|---|---|
| User Registration | Customers can register and log in successfully |
| Product Management | Administrators can create, edit, and delete products |
| Shopping Cart | Customers can add, update, and remove products |
| Checkout | Customers can submit orders successfully |
| Payment Integration | Payment transactions can be verified |
| Order Management | Administrators can manage order statuses |
| Multi-Currency | USD and KHR are supported |
| Admin Dashboard | Administrators can manage system operations |
| Security | Authentication, CSRF protection, and SQL injection prevention are implemented |
| Reporting | Administrators can view and export sales reports |

---

# 3. Project Scope

## 3.1 In-Scope Features

The project includes the following functionalities.

### A. Customer Portal

- Customer registration and login.
- Customer account activation.
- Customer profile management.
- Billing and shipping address management.
- Product browsing.
- Product search and filtering.
- Product detail pages.
- Product reviews and ratings.
- Wishlist management.
- Shopping cart management.
- Checkout process.
- Order history.
- Order status tracking.

### B. Product Management

- Add new products.
- Edit existing products.
- Delete products.
- Upload product images.
- Manage product sizes and colors.
- Manage product stock quantities.
- Organize products into categories.
- Manage product availability.

### C. Shopping Cart & Checkout

- Add products to cart.
- Update product quantities.
- Remove products from cart.
- Calculate subtotal and total.
- Apply discount coupons.
- Calculate shipping fees.
- Select billing and shipping addresses.
- Confirm customer orders.

### D. Payment Integration

The platform supports the following payment methods:

1. **Bakong KHQR** – Dynamic QR code generation and transaction verification.
2. **Bank Transfer** – Manual bank deposit verification.
3. **PayPal** – Online payment processing and IPN verification.

### E. Currency Management

- United States Dollar (USD).
- Cambodian Riel (KHR).
- Dynamic exchange rate configuration.
- Currency switching.
- Cambodian 100-Riel cash rounding where applicable.

### F. Administration Dashboard

- Admin authentication.
- Product management.
- Category management.
- Customer management.
- Order management.
- Payment management.
- Coupon management.
- Shipping cost management.
- Website settings.
- Sales reports.
- CSV export.

## 3.2 Out-of-Scope Features

The following features are not included in the initial project scope:

- Native Android and iOS mobile applications.
- AI-based product recommendation systems.
- Advanced warehouse management.
- Automated third-party delivery tracking.
- Multi-vendor marketplace functionality.
- Enterprise-level ERP integration.

These features may be considered for future development.

---

# 4. Project Stakeholders

| Stakeholder | Role | Responsibility |
|---|---|---|
| Pharino | Project Team Member | Development support and project collaboration |
| Yean Seu | Database Developer | Database research, design, and optimization |
| Sopheak | Backend Developer | PHP backend development and system integration |
| Koem Poch | Documentation & Project Tracking | GitHub Wiki, documentation, and Kanban management |
| Chhay Udom | UI/UX Developer | User interface design and frontend integration |
| Choeur Rathany | Team Coordinator | Team coordination and project progress monitoring |
| Customers | End Users | Browse products and purchase items |
| Administrators | System Operators | Manage products, orders, customers, and reports |

---

# 5. Project Team Structure & Responsibilities

## 5.1 Team Roles

### Yean Seu – Database Developer
Responsibilities:
- Research database requirements.
- Design database schema.
- Create Entity Relationship Diagrams (ERD).
- Define database relationships.
- Optimize SQL queries.
- Maintain database consistency.

### Sopheak – Backend Developer
Responsibilities:
- Develop PHP backend functionality.
- Implement authentication and authorization.
- Develop product and order management.
- Integrate payment gateways.
- Implement database operations.
- Handle application errors.

### Koem Poch – Documentation & Project Tracking
Responsibilities:
- Maintain GitHub Wiki.
- Prepare project documentation.
- Update meeting minutes.
- Maintain the Kanban Board.
- Track development progress.
- Document system architecture and requirements.

### Chhay Udom – UI/UX Developer
Responsibilities:
- Design website interfaces.
- Develop responsive layouts.
- Improve customer shopping experience.
- Implement frontend components.
- Integrate frontend with backend services.
- Conduct UI testing.

### Choeur Rathany – Team Coordinator
Responsibilities:
- Coordinate team activities.
- Assign and monitor development tasks.
- Organize team meetings.
- Review project milestones.
- Monitor overall project progress.
- Support communication between team members.

### Pharino – Development Support
Responsibilities:
- Support development activities.
- Participate in system testing.
- Review project requirements.
- Assist with integration and documentation.
- Collaborate with team members to resolve issues.

---

# 6. Technology Stack

| Technology | Version | Purpose |
|---|---|---|
| PHP | 7.4 / 8.2+ | Backend development |
| MySQL | 5.7+ | Relational database |
| MariaDB | 10.3+ | Alternative database engine |
| HTML5 | Latest | Website structure |
| CSS3 | Latest | Website styling |
| JavaScript | ES6+ | Client-side functionality |
| jQuery | 2.2.4 | DOM and AJAX operations |
| Bootstrap | 3.3.7 | Responsive UI framework |
| PDO | PHP Extension | Database connectivity |
| Composer | 2.x | PHP dependency management |
| Git | Latest | Version control |
| GitHub | Cloud Platform | Source code and project collaboration |
| Bakong KHQR SDK | ^1.2 | Cambodian QR payment integration |
| Endroid QR Code | ^5.0 | QR code generation |

---

# 7. Project Deliverables

The following deliverables are expected throughout the project lifecycle.

| No. | Deliverable | Description |
|---|---|---|
| 1 | Project Charter | Project overview, objectives, and scope |
| 2 | Project Requirements | Functional and non-functional requirements |
| 3 | Stakeholder Analysis | Identification of project stakeholders |
| 4 | System Architecture | High-level system architecture |
| 5 | Database Design | ERD and database schema |
| 6 | UI/UX Mockups | Website design and interface |
| 7 | Customer Portal | Customer-facing eCommerce website |
| 8 | Admin Dashboard | Administrative management system |
| 9 | Payment Integration | Bakong KHQR, Bank Transfer, and PayPal |
| 10 | Testing Report | Functional and integration testing results |
| 11 | Deployment Guide | Installation and deployment instructions |
| 12 | User Manual | Customer and administrator instructions |
| 13 | Final Presentation | Project demonstration and summary |

---

# 8. Project Timeline & Milestones

| Phase | Period | Activities | Expected Deliverables |
|---|---|---|---|
| Phase 1 | May 2026 | Project planning and requirement analysis | Project Charter |
| Phase 2 | May 2026 | Database research and system design | ERD and Architecture |
| Phase 3 | June – July 2026 | Frontend and backend development | Core Website Modules |
| Phase 4 | August – September 2026 | Product, cart, and customer management | Integrated eCommerce Features |
| Phase 5 | October 2026 | Payment and order management integration | Payment & Order Modules |
| Phase 6 | November 2026 | System testing and security review | Testing Report |
| Phase 7 | November 2026 | Documentation and final preparation | Final Project Documentation |

---

# 9. Project Risks & Mitigation Strategies

| Risk | Potential Impact | Mitigation Strategy |
|---|---|---|
| Database connection failure | Application downtime | Validate database configuration and connectivity |
| SQL Injection | Data security compromise | Use PDO Prepared Statements |
| Payment API failure | Payment verification delays | Implement error handling and manual verification |
| Invalid payment transactions | Financial loss | Verify transactions through NBC API |
| Product stock inconsistency | Incorrect inventory | Use database transactions and stock validation |
| Security vulnerabilities | Unauthorized access | Implement CSRF, XSS, and authentication protection |
| Development delays | Missed milestones | Track tasks through Kanban |
| Team communication issues | Reduced productivity | Conduct regular team meetings |
| Server configuration errors | Deployment failure | Test deployment in a staging environment |

---

# 10. Communication & Project Management Plan

## 10.1 Communication Channels

| Tool | Purpose |
|---|---|
| Telegram | Team communication and meetings |
| GitHub | Source code management |
| GitHub Wiki | Project documentation |
| GitHub Projects | Task tracking and Kanban Board |
| MySQL / MariaDB | Database development and testing |

## 10.2 Meeting Schedule

- Weekly team progress meetings.
- Development task reviews.
- Database and integration discussions.
- Testing and bug-fixing sessions.
- Milestone and project status reviews.

## 10.3 Project Tracking

The team uses GitHub Projects to manage development tasks through the following Kanban workflow:

1. Backlog
2. To Do
3. In Progress
4. In Review
5. Testing
6. Done

---

# 11. Quality Assurance & Testing Strategy

The project follows a testing strategy to verify system functionality, reliability, and security.

### Functional Testing
- Customer registration and login.
- Product browsing and searching.
- Shopping cart operations.
- Checkout and order creation.
- Coupon validation.
- Payment processing.
- Admin management.

### Integration Testing
- PHP and MySQL connectivity.
- Frontend and backend integration.
- Bakong API communication.
- Payment status synchronization.
- Order and inventory synchronization.

### Security Testing
- SQL injection prevention.
- XSS protection.
- CSRF token validation.
- Session authentication.
- Administrator access control.
- Payment transaction verification.

### Performance Testing
- Page loading performance.
- Database query optimization.
- AJAX response performance.
- Concurrent shopping cart operations.

---

# 12. Project Constraints & Assumptions

## 12.1 Constraints

- The application is primarily developed using PHP.
- MySQL / MariaDB is used for relational data storage.
- Internet connectivity is required for online payment verification.
- Bakong API access depends on NBC service availability and valid credentials.
- Project development is managed within the team's available time and resources.

## 12.2 Assumptions

- Customers have access to an internet connection.
- Administrators have valid accounts and permissions.
- The hosting environment supports the required PHP extensions.
- The database server is available during normal operation.
- Payment gateway credentials are provided through authorized channels.

---

# 13. Project Approval & Authorization

This Project Charter establishes the initial direction, scope, objectives, responsibilities, and development approach for eCommerceSite-PHP.

The project team agrees to use this document as a reference for development activities, communication, project monitoring, and final delivery.

| Name | Role | Approval |
|---|---|---|
| Choeur Rathany | Team Coordinator | Pending |
| Yean Seu | Database Developer | Pending |
| Sopheak | Backend Developer | Pending |
| Koem Poch | Documentation & Project Tracking | Pending |
| Chhay Udom | UI/UX Developer | Pending |
| Pharino | Development Support | Pending |

---

# 14. Conclusion

The eCommerceSite-PHP project aims to deliver a complete online shopping platform that combines customer-friendly shopping functionality with powerful administrative management tools.

Through PHP backend development, MySQL database integration, responsive frontend design, and Bakong KHQR payment integration, the project seeks to provide a secure, reliable, and convenient eCommerce solution.

This Project Charter serves as the foundation for project planning, development, team collaboration, monitoring, and successful project delivery.

---

**Project Name:** eCommerceSite-PHP  
**Team Name:** NextGenZ  
**Document:** Project Charter  
**Project Period:** May – November 2026  
**Status:** Project Documentation