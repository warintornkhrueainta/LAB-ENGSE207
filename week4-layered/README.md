# 📌 Week 4: Task Board API  
## Layered Architecture (3-Tier)

RESTful API สำหรับระบบ **Task Board** พัฒนาด้วยแนวคิด  
**Layered Architecture (3-Tier Architecture)** เพื่อแยกความรับผิดชอบของระบบออกเป็นชั้นอย่างชัดเจน

---

## 🏗 Architecture Overview

โครงสร้างการทำงานของระบบ:

Client → Controller → Service → Repository → Database

### 1️⃣ Presentation Layer (`src/controllers/`)
- รับ HTTP Request
- ตรวจสอบข้อมูลเบื้องต้น (Validation)
- เรียกใช้งาน Service Layer
- ส่ง HTTP Response กลับเป็น JSON

> ไม่มี Business Logic อยู่ใน Layer นี้

---

### 2️⃣ Business Logic Layer (`src/services/`)
- ตรวจสอบกฎทางธุรกิจ
- ควบคุม workflow
- จัดการ exception
- แปลงข้อมูลก่อนส่งต่อ

> เป็น Layer หลักของระบบ

---

### 3️⃣ Data Access Layer (`src/repositories/`)
- ติดต่อฐานข้อมูล SQLite
- เขียน SQL Queries
- จัดการ CRUD
- Mapping ข้อมูล

> ไม่มี Business Logic อยู่ใน Layer นี้

---

## 📂 Project Structure


week4-layered/
├── src/
│ ├── controllers/ # Presentation Layer
│ ├── services/ # Business Logic Layer
│ ├── repositories/ # Data Access Layer
│ ├── models/ # Data Models
│ └── middleware/ # Express middleware
├── database/ # SQLite database file
├── public/ # Static files
├── .env
├── package.json
└── server.js


---

## ⚙️ Installation

```bash
npm install
🔧 Environment Configuration

สร้างไฟล์ .env

NODE_ENV=development
PORT=3000
DB_PATH=./database/tasks.db
LOG_LEVEL=debug
▶️ Run Project
Development Mode
npm run dev
Production Mode
npm start
🌐 API Endpoints
📌 Tasks
Method	Endpoint	Description
GET	/api/tasks	ดึง tasks ทั้งหมด
GET	/api/tasks/:id	ดึง task ตาม ID
POST	/api/tasks	สร้าง task ใหม่
PUT	/api/tasks/:id	อัปเดต task
DELETE	/api/tasks/:id	ลบ task
📊 Statistics
Method	Endpoint	Description
GET	/api/tasks/stats	ดึงสถิติ tasks
🔄 Custom Action
Method	Endpoint	Description
PATCH	/api/tasks/:id/next-status	เปลี่ยนสถานะไปขั้นถัดไป
📏 Business Rules

ชื่อ Task ต้องมี 3–100 ตัวอักษร

ถ้า Priority = HIGH ต้องมี description

ไม่สามารถเปลี่ยนสถานะจาก DONE → TODO

Status ที่ใช้ได้:

TODO

IN_PROGRESS

DONE

Priority ที่ใช้ได้:

LOW

MEDIUM

HIGH

🔁 Example Workflow

เมื่อสร้าง Task ใหม่:

Client
→ Controller (validate input)
→ Service (check business rules)
→ Repository (insert into database)
→ SQLite Database

🧠 Advantages

✅ Maintainability

✅ Testability

✅ Separation of Concerns

✅ Scalable Structure

✅ Clear Responsibility

⚖️ Trade-offs

❌ โครงสร้างซับซ้อนขึ้น

❌ จำนวนไฟล์เพิ่ม

❌ Overhead ระหว่าง layers

🛠 Technologies

Node.js 20+

Express.js 4.18+

SQLite3 5.1+

dotenv

👨‍💻 Developer

วรินทร เครืออินตา
ENGSE207 – Week 4
Layered Architecture Implementation