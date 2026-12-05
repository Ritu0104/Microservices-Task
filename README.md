# Microservices-Task

## Overview
This document provides details on testing various services after running the `docker-compose` file. These services include User, Product, Order, and Gateway Services. Each service has its own endpoints for testing purposes.

---

## Services and Endpoints

### **User Service**
- **Base URL:** `http://localhost:3000`
- **Endpoints:**
  - **List Users:**  
    ```
    curl http://localhost:3000/users
    ```
    Or open in your browser: [http://localhost:3000/users](http://localhost:3000/users)

    <img width="292" height="233" alt="user-service" src="https://github.com/user-attachments/assets/ffa479bb-fcff-4095-afbe-7b03f576fde1" />


---

### **Product Service**
- **Base URL:** `http://localhost:3001`
- **Endpoints:**
  - **List Products:**  
    ```
    curl http://localhost:3001/products
    ```
    Or open in your browser: [http://localhost:3001/products](http://localhost:3001/products)

    <img width="332" height="235" alt="user-service_products" src="https://github.com/user-attachments/assets/ce8ab1e0-ff02-4eaa-ac49-6167b7ae2c09" />


---

### **Order Service**
- **Base URL:** `http://localhost:3002`
- **Endpoints:**
  - **List Orders:**  
    ```
    curl http://localhost:3002/orders
    ```
    Or open in your browser: [http://localhost:3002/orders](http://localhost:3002/orders)

    <img width="335" height="208" alt="order-service" src="https://github.com/user-attachments/assets/d313c71a-7072-4946-b5c7-a42e7ff2d778" />


---

### **Gateway Service**
- **Base URL:** `http://localhost:3003/api`
- **Endpoints:**
  - **Users:**  
    ```
    curl http://localhost:3003/api/users
    <img width="341" height="185" alt="gateway-service_users" src="https://github.com/user-attachments/assets/7ec17c5b-0fb5-4168-ae90-87cf6d488daa" />

    ```
  - **Products:**  
    ```
    curl http://localhost:3003/api/products
    <img width="332" height="223" alt="gateway-service_products" src="https://github.com/user-attachments/assets/79d72c7e-eda8-4edf-8061-1830539b9a8e" />

    ```
  - **Orders:**  
    ```
    curl http://localhost:3003/api/orders
    <img width="332" height="149" alt="gateway-service_orders" src="https://github.com/user-attachments/assets/125a0a6b-b9c8-44d5-8d8e-4cfab159eabd" />

    ```

---

## Instructions
1. Start all services using the `docker-compose` file:
   ```
   docker-compose up
   <img width="685" height="177" alt="docker-compose-up" src="https://github.com/user-attachments/assets/77734713-7acd-4c8c-b336-90cff6d15e38" />

   
   ```
2. Once the services are running, use the above endpoints to verify the functionality.

Happy testing!
