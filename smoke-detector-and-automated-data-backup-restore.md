# Security Controls in Daily Life

## สมาชิกกลุ่ม (Group Members) & สามารถกดที่ชื่อและจะ link ไปหา github page ของแต่ละคนเลยครับ
1. [นายสุพศิน ตำพะแย รหัสนิสิต 6730200359](https://github.com/K400000/K400000.github.io/blob/main/smoke-detector-and-automated-data-backup-restore.md)
2. [นายกิตติชัย กุลจารุหิรัณย์ 6730200421](https://github.com/kittikul00/kittikul00.github.io/blob/main/smoke-detector-and-automated-data-backup-restore.mdsmoke-detector-and-automated-data-backup-restore.md)
3. [นายปิยกร คชานนท์ 6730200227](https://github.com/Shiseko/Shiseko.github.io/blob/main/smoke-detector-and-automated-data-backup-restore.md)
4. [นายมาวิน บุญศรี 6730200308](https://github.com/Mawinbosri/Mawinbosri.github.io/blob/main/smoke-detector-and-automated-data-backup-restore.md)

![GroupWork](./image/security_control_group.jpg)

---
## 1. Smoke Detector (เครื่องตรวจจับควันไฟ)

- **สถานที่พบเห็น:** หอในมหาวิทยาลัย, ร้านสะดวกซื้อ, โรงพยาบาล, ห้างสรรพสินค้า
- **Type of Security Control:** `Physical Control`
  - **เหตุผล:** เป็นอุปกรณ์ฮาร์ดแวร์ที่จับต้องได้ ติดตั้งในสภาพแวดล้อมทางกายภาพจริงเพื่อเฝ้าระวังอัคคีภัยโดยตรง ไม่ใช่ซอฟต์แวร์หรือกฎระเบียบที่เป็นเอกสาร
- **Control Function:** `Detective Control`
  - **เหตุผล:** ไม่ได้ป้องกันไม่ให้เกิดประกายไฟตั้งแต่ต้น แต่ทำหน้าที่ **ตรวจจับ (Detect)** อนุภาคควันหรือความร้อนผิดปกติขณะเกิดเหตุ แล้วส่งเสียงเตือนภัยเพื่อให้รับรู้และระงับเหตุได้ทันท่วงที

---

## 2. Automated Data Backup & Restore (ระบบสำรองและกู้คืนข้อมูลอัตโนมัติ)

- **ระบบที่ใช้งาน:** OneDrive, Google Drive, Line Chat, iClound
- **Type of Security Control:** `Technical Control`
  - **เหตุผล:** เป็นกลไกที่ทำงานผ่านซอฟต์แวร์และระบบคอมพิวเตอร์ โดยใช้อัลกอริทึมจัดเก็บสำเนาและประมวลผลการเรียกคืนข้อมูลอัตโนมัติ ไม่ใช่อุปกรณ์ทางกายภาพหรือข้อบังคับที่เป็นตัวอักษร
- **Control Function:** `Corrective Control`
  - **เหตุผล:** ไม่ได้ป้องกันไม่ให้ไฟล์สูญหายตั้งแต่แรก แต่เข้ามาทำงาน **หลังเกิดความเสียหายขึ้นแล้ว** (เช่น ไฟล์ถูกลบหรือติดมัลแวร์) เพื่อลดผลกระทบและ **กู้คืน (Recover)** ข้อมูลให้กลับมาพร้อมใช้งานตามปกติ
