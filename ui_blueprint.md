# พิมพ์เขียวโครงสร้าง UI (Armza UI Blueprint)

เอกสารฉบับนี้สรุปโครงสร้างหน้าจอทั้งหมดของ Armza เพื่อใช้เป็นแนวทางในการสร้าง UI/UX และการเชื่อมต่อระบบ

---

## 👤 1. ส่วนของผู้ใช้งาน (User Interface)

### A. หน้าเริ่มต้น (Splash Screen)
- **โครงสร้าง:** โลโก้แอนิเมชั่นตรงกลาง, แถบสถานะการโหลด (Loading bar)
- **ฟังก์ชัน:** ตรวจสอบสถานะการล็อกอินและเตรียมความพร้อมของ ZEGO SDK
- **ปลั๊กอินที่ใช้:** `framer-motion` (แอนิเมชั่น)

### B. หน้าเข้าสู่ระบบ (Login / Registration)
- **โครงสร้าง:** พื้นหลังวิดีโอแบบเบลอ, ฟอร์มล็อกอินกระจก (Glassmorphism)
- **ปุ่มและจุดเชื่อมต่อ:**
  - `Guest Login` → ไปยังหน้า Lobby
  - `Phone Login` → เปิดป๊อปอัพยืนยัน OTP
  - `Social (Google/FB)` → เรียก OAuth 
- **ฟังก์ชัน:** ยืนยันตัวตนผ่าน JWT และรับ Token

### C. หน้าห้องโถง (Lobby)
- **โครงสร้าง:** Header (โปรไฟล์, ยอดเงิน), แถบค้นหา, แถบกรองหมวดหมู่, รายการห้องแบบการ์ด (Grid)
- **องค์ประกอบในการ์ดห้อง:** รูป Host, ชื่อห้อง, จำนวนคนดู, ป้ายหมวดหมู่
- **ปุ่มและจุดเชื่อมต่อ:**
  - `Create Room` → เปิดโมดัลตั้งค่าห้อง
  - `การ์ดห้อง` → เข้าสู่หน้า Live Room
- **ปลั๊กอินที่ใช้:** `lucide-react` (ไอคอน), `tailwind-scrollbar-hide`

### D. หน้าห้องไลฟ์สด (Live Room) - หัวใจของการสื่อสาร
- **ระบบวิดีโอ (ZEGO Express RTC):** 
  - **Publishing:** ใช้ `zg.createStream` และ `zg.startPublishingStream` (รองรับ Multi-bitrate สำหรับผู้ชมที่เน็ตช้า)
  - **Playing:** ใช้ `zg.startPlayingStream` โดยดึงข้อมูล StreamID จาก Room Attributes
- **ระบบ PK Battle (Advanced Signaling):**
  - **Logic:** ใช้ **ZIM Command Message** หรือ **Room Attributes** ในการส่งสัญญาณเริ่ม PK
  - **Display:** ใช้ระบบ **Stream Mixing (Server-side)** เพื่อรวมภาพทั้ง 2 ฝ่ายเป็น Stream เดียวกันสำหรับผู้เข้าชม (ลด Latency และ CPU ภายนอก)
  - **PK Progress Bar:** อัปเดตผ่าน Socket.IO หรือ ZIM Room Attributes ทุกครั้งที่มีการส่งของขวัญ
- **ระบบเอฟเฟกต์ (Zego Effects & Lottie):**
  - **Entrance Effects:** ดรอว์แบนเนอร์ SVG/Lottie ตามเลเวล VIP
  - **Gift Combo:** ระบบนับถอยหลัง 5 วินาทีหากส่งของขวัญชนิดเดิมซ้ำ เพื่อแสดงแอนิเมชั่นคอมโบ
- **ฟีเจอร์พรีเมียม:**
  - **Lucky Draw:** VJ ตั้งรางวัล → ผู้ชมส่งของขวัญเพื่อรับสิทธิ์ → ระบบสุ่ม (Checked by Server)

### E. หน้าสังกัดและครอบครัว (VJ Family / Agency)
- **โครงสร้าง:** หน้ารวมรายชื่อสังกัด, อันดับสังกัดยอดนิยม, และหน้าจัดการภายในครอบครัว
- **ฟังก์ชันผู้ใช้:** ขอเข้าร่วมสังกัด, รับภารกิจครอบครัว (Family Quest) เพื่อแลกไอเทมพิเศษ
- **ฟังก์ชันหัวหน้าสังกัด:** จัดการ VJ, ตรวจสอบยอดรวมรายได้ของสังกัด, แบ่งเปอร์เซ็นต์ค่าคอมมิชชั่น
- **แรงจูงใจเชิงบวก:** ระบบเลเวลครอบครัว (ยิ่งเลเวลสูง ยิ่งได้สิทธิประโยชน์พิเศษในการโปรโมทห้อง)

### F. ฟีเจอร์คอมมูนิตี้ (Community Hub)
- **โครงสร้าง:** หน้า Feed (โมเมนต์), ติดตาม VJ (Follow system), ระบบแจ้งเตือนเมื่อ Live
- **ความน่าเชื่อถือ:** ป้าย Verified VJ, ระบบรีวิว/ให้คะแนน Host (สร้างความมั่นใจแก่ผู้เปย์)

---

## 👑 2. ส่วนของแอดมิน (Admin Dashboard)

### A. หน้าภาพรวม (Overview Dashboard)
- **โครงสร้าง:** แผงสถิติ (Active Users, Rooms, Revenue), กราฟเส้นแสดงกิจกรรม Real-time
- **ฟังก์ชัน:** ดึงข้อมูลสรุปจาก API `/api/admin/stats`
- **ปลั๊กอินที่ใช้:** `recharts` (กราฟ)

### B. การจัดการผู้ใช้ (User Management)
- **โครงสร้าง:** ตารางรายชื่อ (Table), แถบค้นหาตาม UID/ชื่อ
- **ปุ่มและจุดเชื่อมต่อ:**
  - `View Logs` → ดูประวัติการใช้งาน (แชท, การส่งของขวัญ)
  - `Warn/Ban` → เรียกใช้ API จัดการสถานะผู้ใช้
  - `Edit Balance` → ปรับยอดเงิน (สำหรับ Support)

### C. การตรวจสอบห้อง (Room Monitor)
- **โครงสร้าง:** ผังรายการห้องที่เป็นแบบ Real-time พร้อมพรีวิวนิ่ง (Snapshot)
- **ปุ่มและจุดเชื่อมต่อ:**
  - `Join Hidden` → เข้าไปดูห้องแบบไม่เปิดเผยตัว
  - `Force Close` → สั่งปิดห้องทันทีเมื่อพบการทำผิดกฎ
- **ปลั๊กอินที่ใช้:** `ZEGO Express (Monitor mode)`

### E. ระบบจัดการสังกัด (Agency / Family Management)
- **โครงสร้าง:** แผงควบคุมสำหรับเจ้าของเอเจนซี่ (Agency Owner)
- **ฟังก์ชัน:** ลงทะเบียนสังกัด, อนุมัติ VJ เข้าสังกัด, ตั้งราคาค่าตัว/สัญญา, ดูรายงานยอดเงินรวมของสังกัด (Revenue Share)
- **ปุ่มและจุดเชื่อมต่อ:** 
  - `Invite VJ` → ส่งคำเชิญไปยังผู้ใช้
  - `Payout Request` → เบิกเงินสดจากยอดรายได้สังกัด
  - `Performance Chart` → กราฟเปรียบเทียบผลงานของ VJ ในสังกัด

---

## 🛠️ รายการปลั๊กอินและจุดเชื่อมต่อ (Plugins & Integration)

| จุดเชื่อมต่อ | เทคโนโลยี / ปลั๊กอิน | วัตถุประสงค์ |
| :--- | :--- | :--- |
| **Real-time Video** | `zego-express-engine-webrtc` | ระบบภาพและเสียงคุณภาพสูง |
| **PK Battle Logic** | `Socket.IO` + `Redis` | จัดการสถานะและคะแนน PK แบบ Real-time |
| **Premium Effects** | `Lottie-web` / `Canvas` | แสดงผล Entrance Effects และ Gift Animations |
| **Chat & Signaling** | `zego-zim-web` | การแชทและอัปเดตสถานะห้อง |
| **UI Components** | `lucide-react` | ไอคอนระบบทั้งหมด |
| **Styling** | `Vanilla CSS` | การออกแบบพรีเมียม (Glassmorphism) |

---

## 🔄 เวิร์กโฟลว์ของผู้ใช้ (User Flow Summary)
1. **Login:** ยืนยันตัวตน → ได้ JWT + ZEGO Token
2. **Lobby:** เลือกห้องหรือสร้างใหม่ → เข้าร่วมห้องผ่าน Socket.IO
3. **In-Room:** 
   - รัน `zg.startPublishingStream` (ถ้าเป็น Host/Speaker)
   - รัน `zg.startPlayingStream` (ถ้าเป็น Listener)
   - เชื่อมต่อ `zim.joinRoom` เพื่อรับส่งแชท
4. **Interaction:** ส่งของขวัญ → API บันทึก DB → Socket ยิง Animation ขึ้นหน้าจอ
5. **Exit:** ล็อกเอ้าท์จากห้องและเซสชัน ZEGO

---

## 📊 ผังอำนาจและการเข้าถึงข้อมูล (Permissions & Data depth)
- **User:** เข้าถึงได้เฉพาะโปรไฟล์ตัวเองและห้องที่ได้รับอนุญาต
- **Host:** มีสิทธิ์จอง Slot (Seat management) และจัดการคนในห้องตัวเอง
- **Admin:** เข้าถึงข้อมูลระดับลึก (Dashboard, User SQL logs) และจัดการข้ามห้องได้ทั้งหมด
