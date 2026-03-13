# Network Topology Editor

<div align="center">

![Network Diagram](./public/logo.png)

**เครื่องมือสร้างและจัดการแผนผังเครือข่าย**

[![React](https://img.shields.io/badge/React-18.3.1-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5.3-blue.svg)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-green.svg)](https://fastapi.tiangolo.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-lightblue.svg)](https://www.sqlite.org/)

[คู่มือการติดตั้ง](#การติดตั้ง) • [วิธีการใช้งาน](#วิธีการใช้งาน) • [คุณสมบัติ](#คุณสมบัติหลัก)

</div>

---

## 📖 เกี่ยวกับระบบ

Network Topology Editor เป็นระบบที่ช่วยให้คุณสามารถ:

- **สร้างแผนผังเครือข่าย** ด้วยอุปกรณ์เครือข่ายที่หลากหลาย
- **จัดการโปรเจกต์** หลายโปรเจกต์พร้อมระบบ authentication
- **ส่งออกไฟล์** ในรูปแบบต่างๆ (PNG, SVG, JSON)
- **บันทึกและโหลด** topology อัตโนมัติ

---

## 🚀 การติดตั้ง

### 📋 ความต้องการของระบบ

#### สำหรับ Frontend:
- **Node.js** >= 18.0.0
- **npm** หรือ **yarn**

#### สำหรับ Backend:
- **Python** >= 3.8
- **SQLite** (รวมมากับ Python แล้ว)

### 🔧 การติดตั้งแบบ Step-by-Step

#### 1️⃣ Clone โปรเจกต์

```bash
git clone https://github.com/wiraphong65/Network-Topology-Editor.git
cd Network-Topology-Editor
```

#### 2️⃣ ตั้งค่า Backend

```bash
cd backend

# สร้าง Virtual Environment
python -m venv venv

# เปิดใช้งาน Virtual Environment
# Windows
venv\\Scripts\\activate
# macOS/Linux
source venv/bin/activate

# ติดตั้ง Dependencies
pip install -r requirements.txt

# สร้างไฟล์ .env
cp .env.example .env
```

**แก้ไขไฟล์ `.env`:**
```env
# Database Configuration (SQLite - ไม่จำเป็นต้องแก้ไข)
DATABASE_URL=sqlite:///./network_topology.db

# JWT Configuration
SECRET_KEY=your-super-secret-jwt-key
ACCESS_TOKEN_EXPIRE_MINUTES=480

# Server Configuration
HOST=0.0.0.0
PORT=10800
```

**เริ่มต้น Database:**
```bash
# SQLite database จะถูกสร้างอัตโนมัติเมื่อรันครั้งแรก
# สร้าง Tables
python -c "from app.database import engine; from app import models; models.Base.metadata.create_all(bind=engine)"

# หรือใช้ Alembic (ถ้ามี)
alembic upgrade head
```

#### 3️⃣ ตั้งค่า Frontend

```bash
cd ../  # กลับไปที่ root directory

# ติดตั้ง Dependencies
npm install
# หรือ
yarn install

# สร้างไฟล์ .env.local (ถ้าจำเป็น)
echo "VITE_API_BASE_URL=http://localhost:10800" > .env.local
```

---

## 🏃‍♂️ การรันระบบ

### 🔴 เริ่มต้น Services

#### 1. เริ่ม Backend
```bash
cd backend
python run.py
# Backend จะรันที่ http://localhost:10800
```

#### 2. เริ่ม Frontend
```bash
# Terminal ใหม่
npm run dev
# Frontend จะรันที่ http://localhost:5173
```

### 🌐 เข้าใช้งานระบบ

เปิดเบราว์เซอร์และไปที่: **http://localhost:5173**

---

## 🎯 คุณสมบัติหลัก

### 📊 การสร้างแผนผังเครือข่าย
- **Drag & Drop Interface** - ลากอุปกรณ์จาก toolbar มาวางบน canvas
- **อุปกรณ์เครือข่าย** - PC, Router, Switch, Server, Firewall, ISP
- **การเชื่อมต่อ** - ลากเส้นเชื่อมระหว่างอุปกรณ์
- **Properties Panel** - ตั้งค่าอุปกรณ์ (ชื่อ, IP, พอร์ต)

### 💾 การจัดการโปรเจกต์
- **Multi-Project Support** - สร้างและจัดการหลายโปรเจกต์
- **Auto-Save** - บันทึกอัตโนมัติเมื่อมีการเปลี่ยนแปลง
- **Project Dashboard** - หน้าจัดการโปรเจกต์ทั้งหมด
- **Favorites** - ทำเครื่องหมายโปรเจกต์ที่ใช้บ่อย

### 🔐 ระบบ Authentication
- **User Registration** - สมัครสมาชิกใหม่
- **Login/Logout** - เข้าสู่ระบบและออกจากระบบ
- **JWT Tokens** - ระบบ authentication ที่ปลอดภัย
- **Password Reset** - เปลี่ยนรหัสผ่าน

### 📤 การส่งออกและนำเข้า
- **PNG Export** - ส่งออกเป็นรูปภาพ PNG คุณภาพสูง
- **SVG Export** - ส่งออกเป็น vector graphics
- **JSON Export/Import** - บันทึกและโหลดข้อมูล topology

### ⚡ ฟีเจอร์เพิ่มเติม
- **Undo/Redo** - ย้อนกลับและทำซ้ำการกระทำ
- **Keyboard Shortcuts** - ปุ่มลัดสำหรับการใช้งาน
- **Responsive Design** - รองรับหน้าจอทุกขนาด
- **Error Handling** - จัดการข้อผิดพลาดอย่างเหมาะสม

---

## 🔧 API Documentation

เมื่อ Backend รันแล้ว สามารถดู API documentation ได้ที่:
- **Swagger UI**: http://localhost:10800/docs
- **ReDoc**: http://localhost:10800/redoc

### หลัก API Endpoints:

**Authentication:**
- `POST /auth/register` - สมัครสมาชิก
- `POST /auth/token` - เข้าสู่ระบบ
- `GET /auth/me` - ดูข้อมูลผู้ใช้
- `POST /auth/reset-password` - เปลี่ยนรหัสผ่าน

**Projects:**
- `GET /api/projects` - ดูรายการโปรเจกต์
- `POST /api/projects` - สร้างโปรเจกต์ใหม่
- `GET /api/projects/{id}` - ดูโปรเจกต์
- `PUT /api/projects/{id}` - อัปเดตโปรเจกต์
- `DELETE /api/projects/{id}` - ลบโปรเจกต์

**System:**
- `GET /health` - ตรวจสอบสถานะระบบ

---

## 🛠️ การพัฒนา

### โครงสร้างโปรเจกต์

```
Network-Topology-Editor/
├── backend/                 # FastAPI Backend
│   ├── app/
│   │   ├── routers/        # API Routes
│   │   ├── models.py       # Database Models
│   │   ├── schemas.py      # Pydantic Schemas
│   │   ├── crud.py         # Database Operations
│   │   ├── auth.py         # Authentication
│   │   ├── config.py       # Configuration
│   │   └── main.py         # FastAPI App
│   ├── requirements.txt    # Python Dependencies
│   └── run.py             # Development Server
├── src/                    # React Frontend
│   ├── components/        # React Components
│   ├── contexts/          # React Contexts
│   ├── hooks/            # Custom Hooks
│   ├── services/         # API Services
│   ├── types/            # TypeScript Types
│   └── utils/            # Utility Functions
├── public/               # Static Assets
└── package.json         # Node.js Dependencies
```

### เทคโนโลยีที่ใช้

**Frontend:**
- React 18.3.1 + TypeScript
- @xyflow/react สำหรับ network diagram
- Tailwind CSS + Radix UI
- React Router v6
- Axios สำหรับ API calls

**Backend:**
- FastAPI + Python 3.8+
- SQLAlchemy ORM + SQLite
- JWT Authentication
- Pydantic สำหรับ validation

---

## 📝 License

This project is licensed under the MIT License.

---

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📞 Support

หากมีปัญหาหรือข้อสงสัย สามารถติดต่อได้ที่:
- GitHub Issues: [Create an issue](https://github.com/wiraphong65/Network-Topology-Editor/issues)
- Email: [your-email@example.com]
   - ข้อมูลโครงสร้างเครือข่าย
   - สามารถ Import กลับได้
   - เหมาะสำหรับสำรองข้อมูล

#### 📥 วิธีการส่งออก

1. **เตรียมแผนผัง**
   - จัดตำแหน่ง device ให้เรียบร้อย
   - ตรวจสอบการเชื่อมต่อ

2. **เลือกรูปแบบ**
   - คลิกปุ่ม "Export" (📥)
   - เลือกรูปแบบไฟล์ที่ต้องการ

3. **ดาวน์โหลดไฟล์**
   - ระบบจะสร้างไฟล์และดาวน์โหลดอัตโนมัติ
   - ไฟล์จะถูกบันทึกในโฟลเดอร์ Downloads

### 6️⃣ ระบบ Undo/Redo

#### ⏪ การใช้งาน Undo/Redo

**Keyboard Shortcuts:**
- **Undo**: `Ctrl+Z` (Windows/Linux) หรือ `Cmd+Z` (macOS)
- **Redo**: `Ctrl+Y` (Windows/Linux) หรือ `Cmd+Shift+Z` (macOS)

**การทำงานที่รองรับ:**
- ✅ เพิ่ม/ลบ Device
- ✅ เพิ่ม/ลบ Connection
- ✅ แก้ไข Properties
- ✅ ย้ายตำแหน่ง Device
- ✅ การแก้ไขชื่อและค่าต่างๆ

**Floating Undo Widget:**
- แสดงสถานะ Undo/Redo
- แสดงจำนวนการดำเนินการ
- คลิกเพื่อ Undo/Redo ได้

---

## ⭐ คุณสมบัติหลัก

### 🎨 Network Diagram Editor
- ✅ **Visual Editor**: Drag & drop interface
- ✅ **7 Device Types**: PC, Server, Router, Switch, Firewall, Hub, ISP
- ✅ **Connection Validation**: ตรวจสอบการเชื่อมต่อที่ถูกต้อง
- ✅ **Port Management**: จัดการ port ของแต่ละอุปกรณ์
- ✅ **Auto Layout**: จัดเรียงอัตโนมัติ
- ✅ **Zoom & Pan**: ซูมและเลื่อนแผนผัง
- ✅ **Grid Snap**: จัดตำแหน่งตาม grid

### 🧠 AI-Powered Analysis
- ✅ **Ollama Integration**: ใช้ Local LLM models
- ✅ **Network Topology Analysis**: วิเคราะห์โครงสร้างเครือข่าย
- ✅ **Performance Assessment**: ประเมิน throughput และ bandwidth
- ✅ **Security Recommendations**: แนะนำการปรับปรุงความปลอดภัย
- ✅ **Bottleneck Detection**: ตรวจหาจุดคอขวด
- ✅ **Scalability Suggestions**: คำแนะนำการขยายระบบ

### 📊 Project Management
- ✅ **Multi-Project Support**: รองรับหลายโปรเจกต์
- ✅ **Auto-Save**: บันทึกอัตโนมัติ
- ✅ **Project History**: ประวัติการแก้ไข
- ✅ **Cloud Sync**: ซิงค์ข้อมูลกับ database
- ✅ **Project Sharing**: แชร์โปรเจกต์ (ถ้ามี user management)

### 📈 Analysis History
- ✅ **Complete History**: เก็บประวัติการวิเคราะห์ทั้งหมด
- ✅ **Project-Based Filtering**: กรองตามโปรเจกต์
- ✅ **Search Functionality**: ค้นหาในประวัติ
- ✅ **Export Analysis**: ส่งออกผลการวิเคราะห์
- ✅ **Performance Metrics**: วัดเวลาการประมวลผล

### 🎯 Export & Import
- ✅ **High-Quality PNG**: ความละเอียดสูง, พื้นหลังโปร่งใส
- ✅ **Scalable SVG**: Vector graphics ขยายได้ไม่เสียคุณภาพ
- ✅ **JSON Format**: ข้อมูลโครงสร้างสำหรับ backup/restore
- ✅ **Viewport Restoration**: กลับไปตำแหน่งเดิมหลัง export
- ✅ **Batch Export**: ส่งออกหลายรูปแบบพร้อมกัน

### 🔧 Advanced Features
- ✅ **Undo/Redo System**: Command pattern implementation
- ✅ **Keyboard Shortcuts**: เพิ่มความเร็วในการทำงาน
- ✅ **Responsive Design**: ใช้งานได้บนทุกหน้าจอ
- ✅ **Dark/Light Mode**: เปลี่ยนธีมได้
- ✅ **Real-time Collaboration**: (ถ้ามีการพัฒนาต่อ)

---

## 🔌 API Documentation

### 🔐 Authentication Endpoints

```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "username": "username",
  "password": "password123"
}
```

```http
POST /auth/token
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}
```

```http
GET /auth/me
Authorization: Bearer <access_token>
```

### 📁 Project Management Endpoints

```http
# Get all projects
GET /api/projects
Authorization: Bearer <access_token>

# Create new project
POST /api/projects
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "name": "My Network Project",
  "description": "Network topology for office",
  "diagram_data": {}
}

# Update project
PUT /api/projects/{project_id}
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "name": "Updated Project Name",
  "diagram_data": {...}
}

# Delete project
DELETE /api/projects/{project_id}
Authorization: Bearer <access_token>
```

### 🤖 AI Analysis Endpoints

```http
# Analyze network topology
POST /ai/analyze
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "nodes": [...],
  "edges": [...],
  "project_id": 1
}

# Check AI service health
GET /ai/health
Authorization: Bearer <access_token>

# Get available models
GET /ai/models
Authorization: Bearer <access_token>
```

### 📊 Analysis History Endpoints

```http
# Get analysis history
GET /api/analysis-history?project_id=1&skip=0&limit=10
Authorization: Bearer <access_token>

# Delete analysis
DELETE /api/analysis-history/{analysis_id}
Authorization: Bearer <access_token>

# Clear all history
DELETE /api/analysis-history/clear-all?project_id=1
Authorization: Bearer <access_token>
```

---

## 🛠️ การแก้ไขปัญหา

### ❌ ปัญหาที่พบบ่อย

#### 1. **Ollama Service ไม่ทำงาน**
```bash
# ตรวจสอบสถานะ
ollama list

# เริ่ม service ใหม่
ollama serve

# ตรวจสอบ port
netstat -an | grep 11434
```

#### 2. **Database Connection ผิดพลาด**
```bash
# ตรวจสอบไฟล์ SQLite
ls -la network_topology.db

# ตรวจสอบการเชื่อมต่อ
sqlite3 network_topology.db ".tables"
```

#### 3. **Frontend ไม่เชื่อมต่อ Backend**
- ตรวจสอบ `VITE_API_BASE_URL` ในไฟล์ `.env.local`
- ตรวจสอบ CORS settings ใน backend
- ตรวจสอบว่า backend ทำงานที่ port 8007

#### 4. **AI Analysis ไม่ทำงาน**
```bash
# ตรวจสอบ AI model
ollama list

# ทดสอบ API
curl -X POST http://localhost:11434/api/generate \\
  -H "Content-Type: application/json" \\
  -d '{"model": "llama2", "prompt": "Hello"}'
```

### 🔧 การ Debug

#### Backend Logs
```bash
# ใน terminal ที่รัน backend
tail -f logs/app.log  # ถ้ามี logging file

# หรือดู console output
```

#### Frontend Debug
```javascript
// เปิด Browser DevTools (F12)
// ดู Console และ Network tabs
// ตรวจสอบ API calls และ error messages
```

#### Database Debug
```bash
# เปิด SQLite database
sqlite3 network_topology.db

# ใน SQLite prompt:
.tables                    -- ดู tables ทั้งหมด
.schema users             -- ดู schema ของ table users

# ตรวจสอบข้อมูล users
SELECT * FROM users LIMIT 5;

# ตรวจสอบข้อมูล projects  
SELECT * FROM projects LIMIT 5;

# ตรวจสอบ analysis history
SELECT * FROM ai_analysis_history ORDER BY created_at DESC LIMIT 5;

# ออกจาก SQLite
.quit
```

---

## 🚀 การ Deploy Production

### 🌐 Frontend (Static Hosting)

```bash
# Build production
npm run build

# Deploy ไป web server (nginx, apache, vercel, netlify)
# Files อยู่ในโฟลเดอร์ dist/
```

### 🖥️ Backend (Server Deployment)

```bash
# ใช้ Docker
docker build -t network-analyzer-backend .
docker run -p 8007:8007 network-analyzer-backend

# หรือใช้ systemd service
sudo nano /etc/systemd/system/network-analyzer.service
sudo systemctl enable network-analyzer
sudo systemctl start network-analyzer
```

### 🐳 Docker Compose (แนะนำ)

```yaml
# docker-compose.yml
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8007:8007"
    environment:
      - DATABASE_URL=sqlite:///./network_topology.db
    volumes:
      - ./backend/network_topology.db:/app/network_topology.db
  
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama

volumes:
  ollama_data:
```

---

## 📚 การพัฒนาต่อ

### 🔧 Development Setup

```bash
# Clone repo
git clone <repo-url>
cd Local-AI-Network-Diagram-Analyzer-with-Ollama

# ติดตั้ง dependencies
npm install
cd backend && pip install -r requirements.txt

# เริ่ม development
npm run dev
```

### 🏗️ โครงสร้างโปรเจกต์

```
Local-AI-Network-Diagram-Analyzer-with-Ollama/
├── 📁 backend/                 # FastAPI Backend
│   ├── 📁 app/                # Application code
│   │   ├── 📁 routers/        # API routes
│   │   ├── 📄 models.py       # Database models
│   │   ├── 📄 schemas.py      # Pydantic schemas
│   │   └── 📄 main.py         # FastAPI app
│   ├── 📄 requirements.txt    # Python dependencies
│   └── 📄 run.py             # Entry point
├── 📁 src/                    # React Frontend
│   ├── 📁 components/         # React components
│   ├── 📁 contexts/          # Context providers
│   ├── 📁 hooks/             # Custom hooks
│   ├── 📁 services/          # API services
│   └── 📁 utils/             # Utility functions
├── 📁 public/                 # Static assets
├── 📁 docs/                   # Documentation
├── 📄 package.json            # Node dependencies
└── 📄 README.md              # This file
```

### 🤝 การมีส่วนร่วม

1. Fork repository
2. สร้าง feature branch (`git checkout -b feature/amazing-feature`)
3. Commit การเปลี่ยนแปลง (`git commit -m 'Add amazing feature'`)
4. Push ไป branch (`git push origin feature/amazing-feature`)
5. เปิด Pull Request

---

## 📞 การติดต่อและสนับสนุน

### 🐛 รายงานปัญหา
- **GitHub Issues**: [สร้าง issue ใหม่](https://github.com/wiraphong65/Local-AI-Network-Diagram-Analyzer-with-Ollama/issues)
- **Email**: wiraphong65@example.com

### 📖 เอกสารเพิ่มเติม
- **API Docs**: http://localhost:8007/docs (เมื่อรัน backend)
- **DFD Analysis**: [docs/DFD_Analysis.md](docs/DFD_Analysis.md)
- **System Architecture**: [docs/DFD_Visual.md](docs/DFD_Visual.md)

### ⭐ การให้คะแนน
หากคุณชอบโปรเจกต์นี้ กรุณาให้ ⭐ บน GitHub!

---

## 📄 License

MIT License - ดู [LICENSE](LICENSE) สำหรับรายละเอียด

---

<div align="center">

**สร้างด้วย ❤️ โดยใช้ React, FastAPI, และ Ollama AI**

[🔝 กลับไปด้านบน](#local-ai-network-diagram-analyzer-with-ollama)

</div>#   N O - A I  
 