# Week 3: Task Board – Monolithic Architecture

## 📌 Overview

โปรเจกต์นี้เป็นระบบ **Task Board (To-Do List)** พัฒนาโดยใช้  
**Monolithic Architecture** ซึ่งรวม Frontend, Backend และ Database
ไว้ภายในโปรเจกต์เดียว

**Tech Stack**
- Node.js
- Express.js
- SQLite
- HTML, CSS, Vanilla JavaScript

---

## 🏗 Architecture: Monolithic

ลักษณะของ Monolithic Architecture:

- ทุกส่วนทำงานอยู่ในแอปเดียว (Single Application)
- Deploy เป็นหน่วยเดียว
- เหมาะกับโปรเจกต์ขนาดเล็ก / งานทดลอง / งาน Lab

การทำงานโดยรวม:

1. Browser เรียกหน้าเว็บ
2. Frontend (app.js) เรียก API
3. Express รับ request
4. Server query SQLite
5. ส่ง JSON กลับไป
6. Frontend แสดงผลข้อมูล

---

## 📁 Project Structure
2️⃣ Create Database
cd database
sqlite3 tasks.db < schema.sql
cd ..
3️⃣ Run Application
npm run dev

หรือ

npm start
4️⃣ Open Browser
http://localhost:3000