# FOOD DELIVERY APP

# 🍔 Food Delivery App

A full-stack **Food Delivery Application** built with **MERN stack** (MongoDB, Express.js, React.js, Node.js).  
It includes **Admin Dashboard**, **Frontend for users**, and **Backend APIs**.

---

## 📂 Project Structure

food-delivery/
│── Backend/ # Node.js + Express backend with MongoDB
│── admin/ # React admin dashboard (manage orders, food items, users)
│── frontend/ # React frontend for customers (browse, order, cart, checkout)



---

## 🚀 Features

### 👨‍🍳 Customer (Frontend)
- Browse food items by category
- Add to cart / remove from cart
- Place orders with authentication
- Track order status
- Secure login & signup

### 🛠️ Admin Dashboard
- Manage food items (Add / Edit / Delete)
- Manage customer orders
- View order status & update progress
- Upload food images

### ⚙️ Backend
- RESTful API with Express.js
- JWT authentication & authorization
- MongoDB models for users, orders, food items, and cart
- Image upload support

---

## 🖥️ Tech Stack

**Frontend:** React.js, Vite, TailwindCSS  
**Admin Dashboard:** React.js  
**Backend:** Node.js, Express.js, MongoDB  
**Authentication:** JWT  
**Image Uploads:** Multer  

---

## ⚡ Getting Started

### 1️⃣ Clone the repo
```bash
git clone https://github.com/Ashish7983/food-delivery.git
cd food-delivery

### Backend Setup
cd Backend
npm install
npm run dev


## Frontend Setup
cd ../frontend
npm install
npm run dev
