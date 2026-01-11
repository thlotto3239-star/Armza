# Armza social platform

แพลตฟอร์มโซเชียลที่ได้รับแรงบันดาลใจจาก Azar พร้อมระบบห้องไลฟ์สดและแชทแบบเรียลไทม์

## 🚀 วิธีการเริ่มต้น (Getting Started)

### 1. ตั้งค่าสภาพแวดล้อม (Environment Setup)
คัดลอกไฟล์ `.env.example` ไปยัง `.env` ในโฟลเดอร์ `backend`:
```bash
cp backend/.env.example backend/.env
```
แก้ไขข้อมูล `ZEGO_APP_ID`, `ZEGO_SERVER_SECRET`, และ `ZEGO_APP_SIGN` ด้วยข้อมูลจาก ZEGO Console

### 2. รันด้วย Docker (Recommended)
```bash
docker-compose up --build
```

### 3. รันแบบ Manual
**Backend:**
```bash
cd backend
npm install
npm start
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

## 🛠 เทคโนโลยีที่ใช้ (Tech Stack)
- **Frontend:** React (Vite), Tailwind-style CSS, Lucide React
- **Backend:** Node.js, Express, Socket.IO
- **Database:** PostgreSQL, Redis
- **Real-time:** ZEGO SDK (Express Engine, ZIM)

## 📁 โครงสร้างโฟลเดอร์
- `backend/`: เซิร์ฟเวอร์และ API
- `frontend/`: เว็บแอปพลิเคชัน React
- `docker/`: ไฟล์สำหรับ Containerization
