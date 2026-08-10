# zoro-pizza-counter-app
# 🍕 ZORO PIZZA - Counter & Kitchen Management System

A real-time, fast-food counter management system built for pizza shops to manage orders from counter to kitchen. No more shouting orders in the kitchen!

**Live Demo:** https://rehan782101-beep.github.io/zoro-pizza-counter-app/
**Video Demo:** [Add LinkedIn video link]

![Zoro Pizza Banner](https://via.placeholder.com/800x400?text=Add+Your+App+Screenshot+Here)

### ✨ Features

**1. Counter Panel (For Cashier)**
- Take new orders with Customer Name & Mobile
- Auto-generates Order Number (e.g., #ZP-101)
- Add/Remove items with quantity
- Real-time total bill calculation

**2. Kitchen Display System (KDS)**
- Live orders appear instantly in the kitchen
- Order Status: `New -> Cooking -> Ready`
- Beep sound / Color change when order is Ready
- No need to refresh

**3. Billing & Printing**
- One-click Customer Bill generation
- KOT (Kitchen Order Ticket) for thermal printer (80mm support)
- PDF Bill download

**4. Dashboard**
- Today's total sales & total orders
- Pending vs Completed orders

### 🛠️ Tech Stack

- **Frontend:** React.js / HTML, CSS, JavaScript
- **Backend / Realtime:** Firebase Realtime Database / LocalStorage
- **Printing:** jsPDF, window.print API for Thermal Printers
- **Deployment:** Vercel

### 🚀 How to Run Locally

1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/zoro-pizza-counter-app.git
