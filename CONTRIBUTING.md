# Contributing to AccNext

ขอบคุณที่สนใจมีส่วนร่วมในการพัฒนา AccNext!

## 🚀 เริ่มต้น

1. Fork repository
2. Clone fork ของคุณ
3. สร้าง branch ใหม่สำหรับ feature ที่จะพัฒนา
4. Commit การเปลี่ยนแปลง
5. Push ไปยัง branch ของคุณ
6. เปิด Pull Request

## 📝 การตั้งชื่อ Branch

- `feature/` - Feature ใหม่
- `fix/` - แก้ไข Bug
- `docs/` - เอกสาร
- `refactor/` - ปรับปรุงโค้ด
- `test/` - เพิ่ม Tests

ตัวอย่าง: `feature/add-expense-categories`

## 💻 Code Style

### Backend (JavaScript/Node.js)
- ใช้ semicolons
- Indent: 2 spaces
- ตั้งชื่อตัวแปรแบบ camelCase
- ตั้งชื่อ Constants แบบ UPPER_SNAKE_CASE

### Frontend (TypeScript/React)
- ใช้ TypeScript strict mode
- Indent: 2 spaces
- Component names: PascalCase
- File names: kebab-case
- ใช้ Functional Components และ Hooks

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

## 📝 Commit Messages

ใช้รูปแบบ Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: Feature ใหม่
- `fix`: แก้ไข Bug
- `docs`: เอกสาร
- `style`: การจัดรูปแบบโค้ด
- `refactor`: ปรับปรุงโค้ด
- `test`: เพิ่ม Tests
- `chore`: งานอื่นๆ

ตัวอย่าง:
```
feat(income): add receipt upload functionality

- Add multer middleware for file uploads
- Update income model to include receiptUrl field
- Add receipt upload endpoint

Closes #123
```

## 🔍 Pull Request Process

1. อัปเดต README.md หากมีการเปลี่ยนแปลงที่สำคัญ
2. อัปเดต CHANGELOG.md
3. ตรวจสอบว่า Tests ผ่านทั้งหมด
4. รอการ Review จากทีม
5. แก้ไขตาม Feedback (ถ้ามี)

## 🐛 Bug Reports

เมื่อรายงาน Bug กรุณาระบุ:
- คำอธิบายปัญหา
- ขั้นตอนการทำซ้ำ (Steps to reproduce)
- ผลลัพธ์ที่คาดหวัง
- ผลลัพธ์ที่เกิดขึ้นจริง
- Screenshots (ถ้ามี)
- Environment (OS, Browser, Node version)

## 💡 Feature Requests

เมื่อขอ Feature ใหม่ กรุณาระบุ:
- ปัญหาที่ Feature นี้จะแก้ไข
- วิธีการใช้งานที่เสนอ
- ทางเลือกอื่นที่พิจารณาแล้ว
- Context เพิ่มเติม

## 📄 License

การมีส่วนร่วมทั้งหมดจะอยู่ภายใต้ MIT License

## 🙏 ขอบคุณ

ขอบคุณที่มีส่วนร่วมในการพัฒนา AccNext!
