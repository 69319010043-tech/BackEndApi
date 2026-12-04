# ใบงานที่ 2: API Endpoint แบบ CRUD พร้อม Postman Collection

**รายวิชา:** 31901-2005 การพัฒนาซอฟต์แวร์ด้วยเทคโนโลยี Back-End

**หน่วย:** 1 — พัฒนาบริการ API พื้นฐานและจัดการ Endpoint

**โครงงาน:** ระบบแจ้งซ่อมคอมพิวเตอร์และอุปกรณ์ของวิทยาลัย

เอกสารนี้สรุปผลงานตามข้อ 1–5 ในใบสถานการณ์จำลองสัปดาห์ที่ 2 และต่อยอดจาก Use Case/FR ในโปรเจกต์สัปดาห์ที่ 1

## 1. วิเคราะห์สถานการณ์และข้อมูลที่แลกเปลี่ยน

ข้อกำหนดที่แอป ผู้ใช้ และช่างต้องใช้ร่วมกันมีดังนี้

- ผู้แจ้งสร้างคำขอด้วย `computerId` และ `symptom`; ระบบกำหนด `id` และสถานะเริ่มต้น `pending`
- ผู้แจ้งและช่างดูรายการ ดูรายละเอียด และสถานะของคำขอได้ ช่างกรองรายการด้วย `status` ได้
- ช่างแก้สถานะ มอบหมาย `technicianId` และบันทึก `resultNote` ได้
- ผู้แจ้งยกเลิกคำขอได้ก่อนช่างรับงาน
- API รับและส่ง JSON ใช้ prefix `/api/v1` และทรัพยากรพหูพจน์ `/api/v1/repair-requests`
- ฟิลด์ของรายการ: `id`, `computerId`, `symptom`, `status`, `technicianId`, `resultNote`
- สถานะที่รองรับ: `pending`, `in_progress`, `waiting_parts`, `done`; รายการใหม่ต้องเริ่มเป็น `pending`
- `computerId` ต้องเป็นจำนวนเต็มบวก และ `symptom` ต้องเป็นข้อความที่ไม่ว่าง หากข้อมูลนำเข้าไม่ถูกต้องตอบ `400`
- หากหา id ไม่พบ ตอบ `404` และ `{ "message": "Request not found" }`
- ขอบเขตงานนี้เก็บข้อมูลในหน่วยความจำ ยังไม่มี login หรือฐานข้อมูลจริง

**ข้อจำกัดตามขอบเขต:** สถานการณ์ต้องการให้ผู้แจ้งดูคำขอของตน แต่รอบนี้ไม่มีการเข้าสู่ระบบหรือฟิลด์ระบุผู้แจ้ง จึงยังแยกรายการตามเจ้าของไม่ได้; `GET` แสดงรายการในหน่วยความจำทั้งหมด การผูกเจ้าของควรทำหลังเพิ่ม authentication โดยใช้ผู้ใช้ที่ยืนยันตัวตนแล้ว

## 2. ตาราง Endpoint 5 รายการ

| HTTP | Path | ความหมาย / Use Case สัปดาห์ที่ 1 | สำเร็จ | ข้อผิดพลาด |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/repair-requests` | แสดงรายการคำขอ; `?status=pending` ใช้ดูงานรอซ่อม (FR-03, FR-05) | `200` พร้อม JSON array | `400` เมื่อ `status` ไม่อยู่ในรายการที่รองรับ |
| `GET` | `/api/v1/repair-requests/:id` | ดูรายละเอียดและสถานะของคำขอหนึ่งรายการ (FR-03) | `200` พร้อม JSON object | `400` เมื่อ id ไม่ใช่จำนวนเต็มบวก; `404` เมื่อไม่พบ |
| `POST` | `/api/v1/repair-requests` | แจ้งซ่อม ระบุเครื่องและอาการ (FR-02) | `201` พร้อมรายการใหม่ที่สถานะ `pending` | `400` เมื่อ body, `computerId` หรือ `symptom` ไม่ถูกต้อง |
| `PUT` | `/api/v1/repair-requests/:id` | แก้รายละเอียด มอบหมายช่าง และอัปเดตสถานะ/ผลซ่อม (FR-06, FR-07, FR-09) | `200` พร้อมรายการหลังแก้ไข | `400` เมื่อข้อมูลไม่ถูกต้อง; `404` เมื่อไม่พบ |
| `DELETE` | `/api/v1/repair-requests/:id` | ยกเลิกคำขอที่ช่างยังไม่รับ (FR-04) | `204` ไม่มี response body | `404` เมื่อไม่พบ; `409` เมื่อช่างรับงานแล้ว |

คำขอและ response ใช้ JSON ยกเว้นการลบสำเร็จซึ่งตอบ `204 No Content` โดยไม่มี body

## 3. การพัฒนา API

สร้างด้วย Express และแยกความรับผิดชอบเป็น Router, Controller และ Model ดังนี้

- `src/routes/repairRequests.js` ประกาศ route ทั้ง 5 รายการ
- `src/controllers/repairRequestsController.js` ตรวจสอบ body, id และ status แล้วกำหนด HTTP response
- `src/models/repairRequestModel.js` จัดเก็บและแก้ไขข้อมูลจำลองในหน่วยความจำ
- `src/app.js` ติดตั้ง JSON middleware และ mount Router ที่ `/api/v1/repair-requests`

ตัวอย่างสร้างคำขอ:

```http
POST /api/v1/repair-requests
Content-Type: application/json
```

```json
{
  "computerId": 101,
  "symptom": "เปิดเครื่องแล้วไม่มีภาพ"
}
```

ผลลัพธ์ `201 Created`:

```json
{
  "id": 1,
  "computerId": 101,
  "symptom": "เปิดเครื่องแล้วไม่มีภาพ",
  "status": "pending",
  "technicianId": null,
  "resultNote": null
}
```

ตัวอย่างข้อมูลไม่ครบตอบ `400 Bad Request` พร้อมข้อความบอกสาเหตุ เช่น `symptom must be a non-empty string` ส่วน id ที่ไม่พบตอบ `404 Not Found` ตามรูปแบบที่กำหนด

## 4. การตรวจสอบข้อมูลและผลการทำงาน

ตรวจสอบ `computerId`, `symptom`, `status`, `technicianId`, `resultNote` และ id ก่อนอ่านหรือแก้ข้อมูล ทุกกรณีที่ไม่พบรายการตอบ `404` พร้อมข้อความมาตรฐาน รายการใหม่เริ่มที่ `pending`; การสร้างสำเร็จตอบ `201`, การแก้ไขตอบ `200` และการลบสำเร็จตอบ `204` ไม่มี body

กรณีท้าทายตามใบงาน: หากยกเลิกคำขอหลังช่างรับงานแล้ว ระบบตอบ `409 Conflict` และไม่ลบรายการ

## 5. Postman Collection และผลทดสอบ

Collection: [`docs/postman/repair.postman_collection.json`](postman/repair.postman_collection.json)

Base URL: `http://localhost:3000`
นำเข้าไฟล์ใน Postman แล้วรัน Collection เพื่อทดสอบการสร้าง อ่านรายการ/รายละเอียด กรองสถานะ แก้ไข ลบ ตรวจข้อมูลผิดรูปแบบ และกรณีไม่พบรายการ

ผลรันทดสอบ Collection กับ Express server ด้วย Newman (Postman Collection runner):

| รายการ | ผล |
| --- | ---: |
| Requests | 13 ผ่าน, 0 ล้มเหลว |
| Assertions | 16 ผ่าน, 0 ล้มเหลว |
| ครอบคลุม HTTP status | `200`, `201`, `204`, `400`, `404`, `409` |

เริ่มเซิร์ฟเวอร์ด้วย `npm start` จากนั้นรันซ้ำด้วย:

```bash
npx newman run docs/postman/repair.postman_collection.json
```

ข้อมูลเป็น in-memory จึงถูกล้างเมื่อเซิร์ฟเวอร์หยุดหรือเริ่มใหม่

