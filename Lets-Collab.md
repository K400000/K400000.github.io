# 🤝 Let's Collab: Multi-User SSH Session

> **เป้าหมายของงาน:** ทดสอบการเชื่อมต่อผ่านโปรโตคอล SSH เข้าสู่เครื่อง Server (Linux) เดียวกันพร้อมกันหลายเครื่อง โดยแยกผู้ใช้งาน (User) และแยกแอปพลิเคชัน/ระบบปฏิบัติการ เพื่อให้สามารถทำงานร่วมกันได้จริง

---

## 👥 สมาชิกในกลุ่ม

| ลำดับ | ชื่อ-นามสกุล | รหัสนิสิต | Username บน Server |
| :---: | :--- | :---: | :--- |
| 1 | `<ชื่อ-นามสกุล คนที่ 1>` | `<รหัสนิสิต>` | `<user1>` |
| 2 | `<ชื่อ-นามสกุล คนที่ 2>` | `<รหัสนิสิต>` | `<user2>` |
| 3 | `<ชื่อ-นามสกุล คนที่ 3>` | `<รหัสนิสิต>` | `<user3>` |
| 4 | `<ชื่อ-นามสกุล คนที่ 4>` | `<รหัสนิสิต>` | `<user4>` |

---

## 🖥️ ข้อมูลเครื่อง Server (Host Environment)

| รายการ | รายละเอียด |
| :--- | :--- |
| **Platform / Hypervisor** | VirtualBox |
| **Operating System** | CentOS 7 |
| **Network Mode** | Bridged Adapter (เชื่อมต่อ Hotspot วงเดียวกัน) |
| **Server IP Address** | `<ใส่ IP เช่น 172.20.10.3>` |
| **SSH Port** | `22` |
| **SSH Config Adjustment** | ตั้งค่า `UseDNS no` ใน `/etc/ssh/sshd_config` |

---

## 🌐 สรุปการเชื่อมต่อของแต่ละคน (Client Matrix)

| Username | แอปพลิเคชัน / ระบบปฏิบัติการ | Terminal (PTS) | IP ต้นทางที่แสดงใน `who` |
| :--- | :--- | :---: | :--- |
| `<user1>` | Windows PowerShell (Windows) | `pts/0` | `<IP เครื่องที่ 1>` |
| `<user2>` | Git Bash (Windows) | `pts/1` | `<IP เครื่องที่ 2>` |
| `<user3>` | PuTTY (Windows) | `pts/2` | `<IP เครื่องที่ 3>` |
| `<user4>` | Termius (iOS / Android) | `pts/3` | `<IP เครื่องที่ 4>` |

---

## 🛠️ ขั้นตอนและคำสั่งที่ใช้

### 1. สร้างบัญชีผู้ใช้งานสำหรับสมาชิกทุกคน (ทำบนเครื่อง Server)

```bash
# สร้าง User พร้อมกำหนดรหัสผ่าน
useradd <user1> && passwd <user1>
useradd <user2> && passwd <user2>
useradd <user3> && passwd <user3>
useradd <user4> && passwd <user4>
```

### 2. ปรับแต่งค่า SSH ให้แสดงเลข IP จริง

แก้ไขไฟล์ `/etc/ssh/sshd_config` โดยเปลี่ยนเป็น `UseDNS no` เพื่อป้องกันไม่ให้คำสั่ง `who` แสดงชื่อ `gateway` แทนเลข IP จากนั้นรีสตาร์ทบริการ SSH

```bash
vi /etc/ssh/sshd_config
# แก้ไขเป็น: UseDNS no

systemctl restart sshd
```

### 3. ตรวจสอบ IP ของเครื่อง Server

```bash
hostname -I
```

### 4. เชื่อมต่อจากเครื่องสมาชิก (Client)

```bash
ssh <username>@<IP_SERVER>
```

### 5. ตรวจสอบผู้ใช้งานที่ออนไลน์พร้อมกัน

```bash
who
```

---

## 📸 หลักฐานผลการทดลอง

### 1. การสร้าง User บนเครื่อง Server

<!-- แทรกรูปภาพตอนรัน useradd / passwd --> ![Create Users](./images/create-users.png)

### 2. หลักฐานการเชื่อมต่อจากต่างแอป/ระบบ

* **`<user1>`** เชื่อมต่อผ่าน `Windows PowerShell` ![User 1 SSH](./images/user1-powershell.png)

* **`<user2>`** เชื่อมต่อผ่าน `Git Bash` ![User 2 SSH](./images/user2-gitbash.png)

* **`<user3>`** เชื่อมต่อผ่าน `PuTTY` ![User 3 SSH](./images/user3-putty.png)

* **`<user4>`** เชื่อมต่อผ่าน `Termius` ![User 4 SSH](./images/user4-termius.png)

### 3. ผลลัพธ์คำสั่ง `hostname -I` และ `who` บนเครื่อง Server

<!-- แทรกรูปภาพตอนที่ทุกคนออนไลน์ครบทั้ง 4 คน --> ![Who Output](./images/server-who.png)

---

## ✅ สรุปเกณฑ์การให้คะแนน

* \[x\] **1 คะแนน:** สมาชิกทุกคน SSH เข้ามาอยู่ร่วมกันในเครื่องเดียว (ตรวจสอบด้วยคำสั่ง `who`)
* \[x\] **1 คะแนน:** เชื่อมต่อมาจากต่างแอปพลิเคชัน / ต่างระบบปฏิบัติการ
* \[x\] **1 คะแนน:** ใช้บัญชีผู้ใช้งาน (User) ที่สร้างขึ้นมาใหม่เป็นชื่อของตนเอง