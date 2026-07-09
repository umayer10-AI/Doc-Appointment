# 🩺 DocAppointment

DocAppointment is a full-stack doctor appointment booking platform that allows patients to find doctors, book appointments, and manage their bookings with ease. The application provides a clean, responsive interface, secure user authentication, and an efficient appointment management system for both patients and healthcare providers.

---

## 📸 Screenshot

<img width="950" height="454" alt="image" src="https://github.com/user-attachments/assets/a9215d00-6e44-4459-831d-1ad01621d4f1" />


---

## 🌐 Live Project

- **Live Website:** https://assignment-9-client-three.vercel.app
- **Client Repository:** https://github.com/umayer10-AI/Assignment-9-client
- **Server Repository:** https://github.com/umayer10-AI/Assignment-9-server

---

## 🛠️ Technologies Used

### Frontend
- React.js
- React Router DOM
- Tailwind CSS
- DaisyUI
- Firebase Authentication
- Axios
- React Icons

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### Deployment
- Vercel
- Render
- MongoDB Atlas

---

## ✨ Core Features

- 🔐 Secure user authentication (Email/Password & Google Sign-in)
- 👨‍⚕️ Browse doctors by specialty
- 📅 Book doctor appointments
- 📋 View and manage booked appointments
- ❌ Cancel appointments
- 👤 User profile management
- 🔒 Protected routes
- 📱 Fully responsive design
- ⚡ Fast and intuitive user interface

---

## 📦 Dependencies

### Client

```bash
react
react-router-dom
firebase
axios
tailwindcss
daisyui
react-icons
react-hot-toast
```

### Server

```bash
express
mongodb
mongoose
cors
dotenv
nodemon
```

---

## ⚙️ Run Locally

### 1. Clone the repositories

```bash
git clone https://github.com/umayer10-AI/Assignment-9-client.git
git clone https://github.com/umayer10-AI/Assignment-9-server.git
```

### 2. Install dependencies

Client

```bash
cd docappointment-client
npm install
```

Server

```bash
cd docappointment-server
npm install
```

### 3. Configure environment variables

#### Client (.env.local)

```env
VITE_API_URL=http://localhost:5000

VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

#### Server (.env)

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

### 4. Start the application

Start the backend

```bash
npm start
```

Start the frontend

```bash
npm run dev
```

Open your browser and visit:

```
http://localhost:5173
```

---

## 📁 Project Structure

```
DocAppointment
│── client
│── server
│── public
│── src
│   ├── assets
│   ├── components
│   ├── pages
│   ├── layouts
│   ├── routes
│   ├── hooks
│   └── firebase
│
└── README.md
```

---

## 🔗 Resources

- 🌐 Live Site: https://assignment-9-client-three.vercel.app
- 💻 Client Repository: https://github.com/umayer10-AI/Assignment-9-client
- ⚙️ Server Repository: https://github.com/umayer10-AI/Assignment-9-server

---

## 👨‍💻 Author

**Umayer Ahmad**

- GitHub: https://github.com/umayer10-AI
- LinkedIn: https://www.linkedin.com/in/umayer-ahmad/

---

## 📄 License

This project is developed for learning and portfolio purposes.
