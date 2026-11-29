# False Rejection Rate (FRR)

**False Rejection Rate (FRR)** หรือ **Type I Error** ในระบบยืนยันตัวตนด้วยชีวมิติ (Biometric Authentication)

---

## Definitions

* **ตาม [CISSP](https://www.isc2.org/certifications/cissp/cissp-student-glossary) :**
  > "The rate at which a biometric authentication system erroneously denies access to an authorized user."  

* **ตาม [Glossary](https://csrc.nist.gov/glossary/term/false_rejection_rate) :**
  > "The proportion of verification transactions with truthful claims of identity that are incorrectly rejected by a biometric system."  

---

## คำแปลด้วย GenAI 2 ค่าย

* **Gemini:**
  **อัตราการปฏิเสธผิดพลาด (False Rejection Rate - FRR):** คือค่าความน่าจะเป็นหรือเปอร์เซ็นต์ที่ระบบรักษาความปลอดภัยแบบชีวมิติ (เช่น สแกนลายนิ้วมือ หรือใบหน้า) ปฏิเสธไม่ให้ผู้ใช้งานที่เป็นเจ้าของตัวจริงเข้าถึงระบบได้ เนื่องจากระบบตรวจจับข้อมูลคลาดเคลื่อน มักเรียกอีกอย่างว่าความผิดพลาดประเภทที่ 1 (Type I Error)

* **Claude:**
  **อัตราการปฏิเสธผิดพลาด (False Rejection Rate: FRR)** คือค่าความน่าจะเป็น (มักแสดงเป็นเปอร์เซ็นต์) ที่ระบบยืนยันตัวตนแบบชีวมิติ เช่น ลายนิ้วมือ ใบหน้า ม่านตา หรือเสียง จะ ปฏิเสธผู้ใช้ที่ได้รับสิทธิ์ถูกต้อง ทั้งที่ควรอนุญาตให้เข้าถึง ผลคือผู้ใช้ตัวจริงถูกกันออกจากระบบโดยไม่สมควร จัดเป็นความผิดพลาดประเภทที่ 1 (Type I Error) และบางครั้งเรียกว่า False Non-Match Rate (FNMR)

---

## ตัวอย่างในโลกความเป็นจริง

* **ในชีวิตประจำวัน:**
  การพยายามปลดล็อกสมาร์ทโฟนด้วย Face ID หรือสแกนลายนิ้วมือหลังล้างมือเปียก นิ้วลอก หรือสวมหน้ากากอนามัยในที่แสงน้อย แม้ว่าจะเป็นเจ้าของเครื่องตัวจริง แต่ระบบแจ้งว่า *"ไม่พบข้อมูล / ลองใหม่อีกครั้ง"* ทำให้เข้าใช้งานไม่ได้ชั่วคราว

* **ในชีวิตการทำงาน:**
  พนักงานบริษัทสแกนม่านตาหรือลายนิ้วมือเพื่อเข้าห้อง Server Room ตามสิทธิ์ที่ได้รับ แต่เครื่องสแกนเกิดความคลาดเคลื่อนจากฝุ่นเกาะเลนส์หรือการตั้งค่าความเข้มงวดของระบบ (Sensitivity/Threshold) ที่สูงเกินไป จนระบบล็อกประตูไม่ให้พนักงานคนนั้นเข้าไปปฏิบัติงานแก้ไขระบบได้ทันเวลา
