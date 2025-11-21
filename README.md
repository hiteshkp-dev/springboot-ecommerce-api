# 🛒 E-Commerce Backend API

A robust, secure, and scalable backend API built with **Java Spring Boot**, designed to handle real-world e-commerce operations including user management, product inventory, and order processing.

## 🚀 Tech Stack
* **Core:** Java 21, Spring Boot 4
* **Database:** MySQL, Hibernate (JPA)
* **Security:** Spring Security, JWT (JSON Web Tokens), BCrypt
* **Tools:** Maven, Postman, Lombok

## 🔑 Key Features
* **🔐 Secure Authentication:** Stateless login system using JWT. Passwords hashed with BCrypt.
* **🛡️ Role-Based Access Control:** * `ADMIN`: Add/Update products.
    * `USER`: Shop, Add to Cart, Place Orders.
* **🛒 Shopping Cart Logic:** Persistent cart management with stock validation.
* **📦 Order Processing:** Atomic transactions to ensure inventory creates orders accurately.

## ⚙️ Installation & Setup
1.  Clone the repo:
    ```bash
    git clone [https://github.com/hiteshkp-dev/springboot-ecommerce-api.git](https://github.com/hiteshkp-dev/springboot-ecommerce-api.git)
    ```
2.  Configure MySQL in `application.properties`.
3.  Run the application using Maven or your IDE.

## 📡 API Endpoints
| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| POST | `/api/auth/register` | Register new user | Public |
| POST | `/api/auth/login` | Login & Get Token | Public |
| GET | `/api/products` | View all products | Authenticated |
| POST | `/api/cart/add` | Add item to cart | User |
| POST | `/api/orders/checkout` | Place order | User |
