# Coffee Shop API (Spring Boot Lab 5)

โปรเจกต์ตัวอย่าง REST API สำหรับจัดการข้อมูลกาแฟ (Coffee) โดยใช้ Spring Boot พร้อมการทำงานแบบ CRUD (Create, Read, Update, Delete) เก็บข้อมูลไว้ใน memory (List) ยังไม่เชื่อมต่อฐานข้อมูลจริง

## โครงสร้างโปรเจกต์

```
src/main/java/com/example/lab5_3955/
├── Model/
│   └── Coffee.java          # คลาส POJO เก็บข้อมูลกาแฟ (id, name, price)
├── Service/
│   └── CoffeeService.java   # Business logic + เก็บข้อมูลใน List (in-memory)
└── Controller/
    └── CoffeeController.java # REST endpoint รับ-ส่งข้อมูลผ่าน HTTP
```

## ความต้องการของระบบ (Requirements)

- Java 17 ขึ้นไป
- Maven
- Spring Boot 3.x

## วิธีรันโปรเจกต์

```bash
mvn spring-boot:run
```

โดย default แอปจะรันที่ `http://localhost:8080`

## Endpoints ทั้งหมด

| Method | Endpoint | คำอธิบาย |
|--------|----------|----------|
| GET | `/coffees` | ดึงรายการกาแฟทั้งหมด |
| GET | `/coffees/{id}` | ดึงข้อมูลกาแฟตาม id |
| POST | `/coffees` | เพิ่มกาแฟใหม่ |
| PUT | `/coffees/{id}` | แก้ไขข้อมูลกาแฟตาม id (name, price) |
| DELETE | `/coffees/{id}` | ลบกาแฟตาม id |

### ตัวอย่าง Request/Response

**GET /coffees**
```json
[
  { "id": 1, "name": "Espresso", "price": 45.0 },
  { "id": 2, "name": "Latte", "price": 55.0 }
]
```

**POST /coffees**

Request body:
```json
{ "name": "Mocha", "price": 60.0 }
```

**PUT /coffees/1**

Request body:
```json
{ "name": "Espresso Doppio", "price": 50.0 }
```

**DELETE /coffees/1**

คืนค่า `204 No Content` เมื่อสำเร็จ หรือ `404 Not Found` ถ้าไม่พบ id

## ทดสอบด้วย Postman
เปิด Postman แล้วสร้าง Request ใหม่
ตั้งค่า Method ให้ตรงกับตารางด้านบน (GET / POST / PUT / DELETE)
ใส่ URL เช่น http://localhost:8080/coffees
สำหรับ POST และ PUT ให้ไปที่แท็บ Body → raw → JSON แล้วใส่ข้อมูลตามตัวอย่างด้านบน
กด Send แล้วดูผลลัพธ์ที่แท็บ Body และสถานะ (Status) มุมขวาบน

## หมายเหตุสำคัญ

- ข้อมูลทั้งหมดเก็บอยู่ใน memory (`List<Coffee>`) เท่านั้น เมื่อรีสตาร์ทแอปข้อมูลจะรีเซ็ตกลับไปเป็นค่าเริ่มต้น (Espresso, Latte)
- ฟิลด์ id จะถูกกำหนดอัตโนมัติโดยระบบ (auto-increment) ตอนเพิ่มข้อมูลใหม่ ไม่ต้องส่ง id มาตอน POST
- getter/setter ในคลาส `Coffee` ต้องตั้งชื่อตาม JavaBean convention (`getId`, `setId`, `getName`, `setName`, `getPrice`, `setPrice`) เพื่อให้ Jackson แปลงเป็น JSON ได้ครบทุกฟิลด์

## คำถาม-คำตอบ (Discussion)

**1. HTTP method แต่ละตัว (GET/POST/PUT/DELETE) ต่างกันอย่างไร**

GET ใช้ดึงข้อมูล ไม่มี body เช่น `GET /coffees` ดึงรายการกาแฟทั้งหมด POST ใช้เพิ่มข้อมูลใหม่ ส่ง body มาด้วย เช่น `POST /coffees` เพิ่มกาแฟ PUT ใช้แก้ไขข้อมูลเดิมทั้งก้อน เช่น `PUT /coffees/1` แก้ name/price ส่วน DELETE ใช้ลบข้อมูล เช่น `DELETE /coffees/1`

**2. ทำไมต้องแยก Controller กับ Service ออกจากกัน**

Controller ทำหน้าที่รับ-ส่ง HTTP request/response อย่างเดียว ส่วน Service เก็บ business logic (เช่นการค้นหา, เพิ่ม, ลบข้อมูล) การแยกทำให้แก้ logic โดยไม่กระทบชั้น API และเทสได้ง่ายขึ้นเพราะเทส Service ได้โดยไม่ต้องยิง HTTP จริง เมื่อโปรแกรมโตขึ้นก็เพิ่ม Service ใหม่หรือเปลี่ยนแหล่งข้อมูล (เช่นเปลี่ยนเป็น database) ได้โดยไม่ต้องแก้ Controller

**3. ข้อมูลใน `List` หายตอนไหน และถ้าไม่อยากให้หายควรทำอย่างไร**

ข้อมูลจะหายทันทีที่แอปถูก restart หรือหยุดทำงาน เพราะเก็บอยู่ใน memory (RAM) ไม่ได้เขียนลง disk เลย ถ้าอยากให้ข้อมูลไม่หายต้องเปลี่ยนไปเก็บในฐานข้อมูลจริง (เช่น MySQL, PostgreSQL) ผ่าน Spring Data JPA แทนการใช้ `List` ธรรมดา

**4. `@RestController`, `@GetMapping`, `@PostMapping`, `@PathVariable`, `@RequestBody` ทำหน้าที่อะไร**

`@RestController` บอกว่าคลาสนี้เป็น controller ที่ return ข้อมูลเป็น JSON โดยตรง (ไม่ใช่ HTML view) `@GetMapping`/`@PostMapping` กำหนดว่า method นี้รับ request แบบ GET/POST ที่ path ไหน `@PathVariable` ใช้ดึงค่าจาก URL เช่น `{id}` มาเป็นตัวแปรใน method ส่วน `@RequestBody` ใช้แปลง JSON ที่ส่งมาใน body ของ request ให้กลายเป็น object ในภาษา Java โดยอัตโนมัติ

## แนวทางต่อยอด (Future Improvements)

- เชื่อมต่อฐานข้อมูลจริงด้วย Spring Data JPA แทนการเก็บใน memory
- เพิ่ม validation (เช่น ราคาห้ามติดลบ, ชื่อห้ามว่าง)
- เพิ่ม exception handling ด้วย `@ControllerAdvice`
