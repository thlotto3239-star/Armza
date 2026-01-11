# 📦 Armza Startup UI Package: พิมพ์เขียวการสร้าง UI ระดับพรีเมียม (Final)

เอกสารฉบับนี้ถูกออกแบบมาเพื่อเป็น "คู่มือคำสั่ง" สำหรับ AI ในการสร้างส่วนหน้าจอ (Frontend) ของ Armza ทั้งระบบ โดยครอบคลุมทุกแง่มุมตั้งแต่ดีไซน์ จิตวิทยาผู้ใช้ ไปจนถึงระบบหลังบ้าน

---

## 🔥 1. แนวคิดและธีมหลัก (Brand Identity & Theme)
- **สไตล์:** Premium Dark Mode + Glassmorphism (กระจกโปร่งแสง)
- **พาเลทสีพรีเมียม:**
  - **Primary:** Deep Indigo (`#1A1C2E`)
  - **Accent:** Electric Purple (`#8B5CF6`) & Emerald Cyan (`#10B981`)
  - **Highlight:** Metallic Gold (`#FFD700`) - ใช้สำหรับ VIP และของขวัญระดับสูง
- **Typography:** Serif สำหรับหัวข้อ (สร้างความหรูหรา), Sans-serif (Inter/Roboto) สำหรับเนื้อหา (ความทันสมัย)
- **Aesthetic:** ใช้ Subtle Gradients และ Micro-animations (การสั่น, การขยายเมื่อ Hover)

---

## 🧭 2. โครงสร้างการนำทาง (Navigation & Routing)
1. `/` (Splash) - โหลดทรัพยากรและ SDK
2. `/auth` - เข้าสู่ระบบแบบพัดพรีเมียม
3. `/lobby` - ศูนย์รวมห้องไลฟ์สด
4. `/room/:id` - ห้องไลฟ์สด (Mode: Normal / PK)
5. `/agency` - หน้าจัดการสังกัด VJ
6. `/profile` - โปรไฟล์และคลังสะสมไอเทม
7. `/admin` - แผงควบคุมหลังบ้าน (แยกสิทธิ์ชัดเจน)

---

## 🎬 3. รายละเอียดหน้าจอ (Detailed Screen Breakdown)

### A. หน้าห้องโถง (Lobby - The Discovery Hub)
- **หมวดหมู่:** แถบเลื่อนด้านบน (เช่น ยอดนิยม, PK ตอนนี้, นานาชาติ, สังกัดเด่น)
- **รายการห้อง (Room Grid):** 
  - การ์ดต้องมีแอนิเมชั่น "Live" สีแดงที่มุม
  - แสดงรูป VJ พร้อมฟิวเตอร์เบลอเบาๆ ที่ขอบ
  - มีไอคอน "สังกัด" กำกับที่ชื่อ Host

### B. หน้าห้องไลฟ์สด (Live Room - The Masterpiece)
- **วิดีโอ Layout:** 
  - **Normal:** 1 Main + 5 Sub slots (Grid 2x3)
  - **PK Combat:** 50/50 Split Screen พร้อมแถบพลัง PK (Purple vs Cyan) ที่กึ่งกลาง
- **ระบบปฏิสัมพันธ์ (Engagement Tools):**
  - **Chat Box:** พื้นหลังกระจก, ข้อความ VIP จะมีสีทองและป้าย Badge
  - **Gift Drawer (ลิ้นชักของขวัญ):** แยกหมวดหมู่ (Basic, Special, Luxury, Combo)
- **Emotional Components:**
  - **Combo Counter:** เมื่อส่งของขวัญซ้ำ เลข Combo จะเด้งขยายใหญ่ขึ้นเรื่อยๆ
  - **Entrance Banner:** แถบสไลด์จากซ้ายเมื่อคนสำคัญเข้าห้อง พร้อมเอฟเฟกต์แสงกระจาย

### C. ระบบสังกัด VJ Family (Agency & Family)
- **VJ Family Hub:** หน้าสังคมที่แสดงอันดับครอบครัว, สิทธิประโยชน์ (เช่น กรอบโปรไฟล์พิเศษ)
- **Agency Dashboard:** 
  - ตารางสถานะ VJ (ออนไลน์/ออฟไลน์)
  - รายงานรายได้แบบเรียลไทม์ (หักเปอร์เซ็นต์อัตโนมัติ)
  - ปุ่มส่งประกาศ (Announcement) ถึง VJ ทุกคนในสังกัด

### D. หน้าสะสมไอเทม (Collection & Profile)
- **Badges:** เหรียญตราจากกิจกรรม PK และระดับการเปย์
- **Item Storage:** คลังของขวัญที่ได้รับ (สามารถนำมาใช้ตั้งโชว์ในห้องไลฟ์ได้)

---

## 👑 4. ฟีเจอร์กระตุ้นพฤติกรรมเชิงบวก (Startup Business Logic)
1. **Lucky Box:** กล่องสุ่มที่จะดรอปในห้องเมื่อมีคนส่งของขวัญครบกำหนด (ดึงคนให้อยู่ในห้องนานขึ้น)
2. **Leaderboard Momentum:** แสดงอันดับ "ท็อปแฟน" 3 อันดับแรกบนหน้าจอวิดีโอ (กระตุ้นความต้องการแข่งขัน)
3. **Follow-to-Unlock:** ฟีเจอร์บางอย่างจะเปิดให้ใช้เมื่อกดติดตาม VJ เท่านั้น

---

## 🛠️ 5. รายการปลั๊กอินและจุดเชื่อมต่อเทคนิค (The Integration Map)

| หน้าที่ | ปลั๊กอิน / เทคโนโลยี | จุดเชื่อมต่อ (Key Point) |
| :--- | :--- | :--- |
| **Real-time Video** | `zego-express-engine-webrtc` | Stream IDs จาก Backend API |
| **Signaling & PK Logic** | `zego-zim-web` + `Socket.IO` | Command Messages สำหรับคะแนน PK |
| **Premium Animations** | `Lottie-web` + `Framer Motion` | JSON ไฟล์จากดีไซเนอร์ |
| **Admin Analytics** | `Recharts` | API Endpoint `/api/admin/metrics` |
| **Auth & Security** | `Firebase Auth` / `JWT Custom` | Token Verification ทุกเซสชัน |

---

## 🛡️ 6. ระบบจัดการหลังบ้าน (Full Admin Flow)
1. **User Audit:** ค้นหาประวัติการแชทและประวัติของขวัญแบบเรียลไทม์
2. **Room Moderation:** ระบบ Preview ภาพนิ่งจากห้องต่างๆ (Snapshot API) เพื่อตรวจสอบความถูกต้อง
3. **Financial Gateway:** ระบบอนุมัติการถอนเงิน (Withdrawal) พร้อมประวัติการทำธุรกรรมจากสังกัดต่างๆ
4. **Maintenance Mode:** สั่งปิดระบบชั่วคราวพร้อมหน้า UI แจ้งเตือนผู้ใช้

---

### 🎨 ข้อความถึง AI ผู้พัฒนา UI:
"จงสร้างอินเตอร์เฟซที่ทำให้ผู้ใช้รู้สึกเหมือนก้าวเข้าไปใน **VIP Club** ที่มีความเป็นมิตร ทุกการสัมผัส (Click/Hover) ต้องมีการตอบสนอง และทุกการส่งของขวัญต้องทำให้ผู้ส่งรู้สึกถึงความภูมิใจและผู้รับรู้สึกประทับใจ"
