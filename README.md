# AccNext - ระบบติดตามรายรับรายจ่าย

ระบบติดตามรายรับรายจ่ายสำหรับห้างหุ้นส่วนจำกัด **Solution NextGen** 

## 📋 ภาพรวมโปรเจค

AccNext เป็นระบบบัญชีที่ออกแบบมาเพื่อช่วยให้ธุรกิจขนาดเล็กและขนาดกลางสามารถจัดการรายรับรายจ่ายได้อย่างมีประสิทธิภาพ พร้อมฟีเจอร์ครบครันสำหรับการจัดทำรายงานทางการเงิน

### ⚡ เทคโนโลยี

**Frontend:**
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- Recharts
- Zustand

**Backend:**
- Node.js + Express
- MySQL + Sequelize ORM
- JWT Authentication
- PDFKit
- Nodemailer

**Infrastructure:**
- Docker & Docker Compose
- Nginx (Reverse Proxy)

## 🚀 Quick Start

### ข้อกำหนดเบื้องต้น

- Node.js 18+
- MySQL 8.0+
- npm หรือ yarn
- Docker & Docker Compose (สำหรับการรันด้วย Docker)

### การติดตั้งแบบ Manual

#### 1. Clone Repository

```bash
git clone <repository-url>
cd accnext
```

#### 2. ติดตั้ง Backend

```bash
cd backend
npm install

# ตั้งค่า Environment Variables
cp env.example .env
# แก้ไขไฟล์ .env ตามความเหมาะสม

# สร้างฐานข้อมูล
mysql -u root -p
CREATE DATABASE accnext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# รัน Migrations & Seeders
npm run migrate
npm run seed

# เริ่มต้น Backend
npm run dev
```

#### 3. ติดตั้ง Frontend

```bash
cd ../frontend
npm install

# ตั้งค่า Environment Variables
cp .env.local.example .env.local

# เริ่มต้น Frontend
npm run dev
```

เปิดเบราว์เซอร์ไปที่:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

### การติดตั้งด้วย Docker

```bash
# Build และรัน Services ทั้งหมด
docker-compose up -d

# รัน Migrations & Seeders
docker-compose exec backend npm run migrate
docker-compose exec backend npm run seed
```

Services:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000
- MySQL: localhost:3306
- Nginx: http://localhost:80

## 📚 คู่มือการใช้งาน

### บัญชีทดสอบ

| บทบาท | อีเมล | รหัสผ่าน | สิทธิ์ |
|--------|-------|----------|--------|
| Admin | admin@accnext.com | password123 | เต็มรูปแบบ |
| Accountant | accountant@accnext.com | password123 | จัดการข้อมูล |
| Viewer | viewer@accnext.com | password123 | ดูข้อมูล |

### ฟีเจอร์หลัก

#### 1. 📊 Dashboard
- สรุปรายรับ รายจ่าย และกำไรสุทธิ
- กราฟแสดงข้อมูลตามหมวดหมู่
- รายการธุรกรรมล่าสุด
- เปรียบเทียบกับเดือนที่แล้ว

#### 2. 💰 จัดการรายรับ
- บันทึกรายรับพร้อมหมวดหมู่
- แนบไฟล์ใบเสร็จ
- กรองและค้นหาข้อมูล
- สร้างใบเสร็จ PDF
- Export ข้อมูลเป็น Excel

#### 3. 💸 จัดการรายจ่าย
- บันทึกรายจ่ายพร้อมหมวดหมู่
- แนบไฟล์ใบเสร็จ
- กรองและค้นหาข้อมูล
- สร้างใบเสร็จ PDF
- Export ข้อมูลเป็น Excel

#### 4. 📈 รายงานการเงิน
- **รายงานรายเดือน**: สรุปรายรับรายจ่ายแยกตามหมวดหมู่
- **รายงานรายปี**: แสดงกราฟแนวโน้มรายปี
- **รายงานช่วงวันที่**: เลือกช่วงเวลาที่ต้องการ
- ดาวน์โหลดรายงาน PDF

#### 5. ⚙️ ตั้งค่า
- แก้ไขข้อมูลส่วนตัว
- เปลี่ยนรหัสผ่าน
- จัดการหมวดหมู่รายรับ/รายจ่าย

#### 6. 🧾 ระบบใบกำกับภาษี
- สร้างและจัดการใบกำกับภาษี
- ระบบลูกค้า/ผู้ขาย
- คำนวณภาษีอัตโนมัติ

## 🏗️ โครงสร้างโปรเจค

```
accnext/
├── backend/                    # Node.js Backend
│   ├── src/
│   │   ├── config/            # Database Config
│   │   ├── controllers/       # Route Controllers
│   │   ├── middleware/        # Express Middleware
│   │   ├── migrations/        # Database Migrations
│   │   ├── models/            # Sequelize Models
│   │   ├── routes/            # API Routes
│   │   ├── seeders/           # Database Seeders
│   │   ├── utils/             # Utility Functions
│   │   └── server.js          # Entry Point
│   └── package.json
├── frontend/                   # Next.js Frontend
│   ├── src/
│   │   ├── app/               # Next.js Pages
│   │   ├── components/        # React Components
│   │   ├── hooks/             # Custom Hooks
│   │   ├── lib/               # API & Utils
│   │   ├── store/             # State Management
│   │   └── types/             # TypeScript Types
│   └── package.json
├── docker-compose.yml          # Docker Compose Config
├── Dockerfile.backend          # Backend Dockerfile
├── Dockerfile.frontend         # Frontend Dockerfile
├── nginx.conf                  # Nginx Configuration
└── README.md                   # Documentation
```

## 🔐 ความปลอดภัย

- ✅ JWT Authentication
- ✅ Password Hashing (bcrypt)
- ✅ Rate Limiting
- ✅ CORS Protection
- ✅ Helmet Security Headers
- ✅ SQL Injection Prevention (Sequelize ORM)
- ✅ XSS Protection

## 📡 API Documentation

### Authentication
- `POST /api/auth/login` - เข้าสู่ระบบ
- `POST /api/auth/register` - สมัครสมาชิก
- `GET /api/users/profile` - ดูข้อมูลผู้ใช้

### Income
- `GET /api/income` - ดูรายการรายรับ
- `POST /api/income` - เพิ่มรายรับ
- `PUT /api/income/:id` - แก้ไขรายรับ
- `DELETE /api/income/:id` - ลบรายรับ

### Expense
- `GET /api/expense` - ดูรายการรายจ่าย
- `POST /api/expense` - เพิ่มรายจ่าย
- `PUT /api/expense/:id` - แก้ไขรายจ่าย
- `DELETE /api/expense/:id` - ลบรายจ่าย

### Reports
- `GET /api/reports/dashboard` - Dashboard Summary
- `GET /api/reports/monthly` - รายงานรายเดือน
- `GET /api/reports/yearly` - รายงานรายปี
- `GET /api/reports/date-range` - รายงานช่วงวันที่

### Categories
- `GET /api/categories` - ดูหมวดหมู่ทั้งหมด
- `POST /api/categories` - เพิ่มหมวดหมู่
- `PUT /api/categories/:id` - แก้ไขหมวดหมู่
- `DELETE /api/categories/:id` - ลบหมวดหมู่

## 🧪 การทดสอบ

```bash
# Backend Tests
cd backend
npm test

# Frontend Tests
cd frontend
npm test
```

## 📦 การ Deploy

### Production Build

```bash
# Backend
cd backend
npm run build
npm start

# Frontend
cd frontend
npm run build
npm start
```

### Docker Production

```bash
docker-compose -f docker-compose.prod.yml up -d
```

## 🔧 การบำรุงรักษา

### Backup ฐานข้อมูล

```bash
# Manual Backup
mysqldump -u root -p accnext > backup_$(date +%Y%m%d).sql

# หรือใช้ API
POST /api/backup/create
```

### ทำความสะอาด Logs

```bash
find backend/logs -name "*.log" -mtime +30 -delete
```

## 🐛 การแก้ไขปัญหา

ดูคู่มือการแก้ไขปัญหาใน [SETUP.md](SETUP.md)

## 📄 License

MIT License

## 👥 ทีมพัฒนา

**Solution NextGen**
- Email: support@solutionnextgen.com
- Website: https://solutionnextgen.com

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/)
- [Express.js](https://expressjs.com/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Sequelize](https://sequelize.org/)

---

**Version:** 1.0.0  
**Last Updated:** December 2024
