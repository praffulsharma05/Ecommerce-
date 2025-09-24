🛒 E-Commerce Web Application

A full-featured eCommerce web application built with modern technologies to provide a seamless shopping experience.

🚀 Features

🔐 User authentication & authorization (Login/Register)

🛍️ Product listing, search & filtering

🛒 Shopping cart & wishlist management

💳 Secure checkout & payment gateway integration

📦 Order management & tracking

🧑‍💻 Admin dashboard for product, category & order management

📱 Fully responsive UI for desktop & mobile

🛠️ Tech Stack

Frontend: React.js, Redux / Context API, TailwindCSS / Material UI

Backend: Node.js, Express.js

Database: MongoDB / PostgreSQL

Authentication: JWT / OAuth

Payments: Stripe / PayPal API

Deployment: Vercel / Netlify (Frontend), Heroku / AWS (Backend)

📂 Project Structure
├── client/              # React frontend
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Application pages
│   │   ├── redux/       # State management
│   │   └── utils/       # Helper functions
│   └── package.json
│
├── server/              # Backend (Node + Express)
│   ├── models/          # Database schemas
│   ├── routes/          # API routes
│   ├── controllers/     # Business logic
│   ├── middleware/      # Auth, error handling
│   └── server.js
│
├── README.md
└── package.json

⚙️ Installation & Setup

Clone the repository:

git clone https://github.com/your-username/ecommerce-app.git
cd ecommerce-app


Install dependencies for both frontend & backend:

cd client && npm install
cd ../server && npm install


Create a .env file in the server folder and add:

PORT=5000
MONGO_URI=your_mongo_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_SECRET_KEY=your_stripe_key


Run the app:

# Backend
cd server && npm run dev

# Frontend
cd client && npm start

📸 Screenshots

 <img width="1830" height="888" alt="Screenshot 2025-09-06 011217" src="https://github.com/user-attachments/assets/797576c0-dc9f-4015-8d8b-f7655677fc23" />
<img width="1808" height="903" alt="Screenshot 2025-09-06 011229" src="https://github.com/user-attachments/assets/a41d34f7-0c4f-488b-9fce-a4cc8314b80e" />
<img width="1826" height="844" alt="Screenshot 2025-09-06 011258" src="https://github.com/user-attachments/assets/624dcf62-fb74-4e5b-a657-a068dfbe76e4" />
<img width="1894" height="890" alt="Screenshot 2025-09-06 011246" src="https://github.com/user-attachments/assets/199f24c6-bc42-4fdb-aed8-3bdae1587694" />


🤝 Contributing

Contributions are welcome! Please fork the repo and submit a pull request.

📄 License

This project is licensed under the MIT License.
