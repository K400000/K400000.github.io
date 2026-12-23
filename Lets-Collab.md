# 🤝 Let's Collab: Multi-User SSH Session

> **เป้าหมายของงาน:** ทดสอบการเชื่อมต่อผ่านโปรโตคอล SSH เข้าสู่เครื่อง Server (Linux) เดียวกันพร้อมกันหลายเครื่อง โดยแยกผู้ใช้งาน (User) และแยกแอปพลิเคชัน/ระบบปฏิบัติการ เพื่อให้สามารถทำงานร่วมกันได้จริง

---

## 🖥️ ข้อมูลเครื่อง Server (Host Environment)

| รายการ | รายละเอียด |
| :--- | :--- |
| **Platform / Hypervisor** | VirtualBox |
| **Operating System** | CentOS 7 |
| **Network Mode** | Bridged Adapter |
| **Server IP Address** | `10.64.38.217` |
| **SSH Port** | `22` |

---

## 🌐 สรุปการเชื่อมต่อของแต่ละคน (Client Matrix)

| Username | แอปพลิเคชัน / ระบบปฏิบัติการ | Terminal (PTS) | IP ต้นทางที่แสดงใน `who` |
| :--- | :--- | :---: | :--- |
| `supasin` | Windows PowerShell (Windows) | `pts/0` | `10.64.36.152` |
| `kittichai` | Git Bash (Windows) | `pts/1` | `10.64.39.92` |
| `piyakorn` | PuTTY (Windows) | `pts/2` | `10.64.37.67` |
| `mawin` | Termius (iOS) | `pts/3` | `10.64.37.94` |

---

## 🛠️ ขั้นตอนและคำสั่งที่ใช้

### 1. สร้างบัญชีผู้ใช้งานสำหรับสมาชิกทุกคน (ทำบนเครื่อง Server)

```bash
useradd supasin
passwd supasin

useradd piyakorn
passwd piyakorn

useradd mawin
passwd mawin

useradd kittichai
passwd kittichai
```

![Create Users](./image/create-users.png)

### 2. ตรวจสอบ IP ของเครื่อง Server

```bash
ip a
```

![Check IP](./image/checkip.png)

### 4. เชื่อมต่อจากเครื่องสมาชิก (Client)

```bash
ssh <username>@<IP_SERVER>
```

### 5. ตรวจสอบผู้ใช้งานที่ออนไลน์พร้อมกัน

```bash
whoami

who
```

---

## ผลลัพธ์
1 supasin Windows PowerShell (Windows)

![lc powershell](./image/lc_powershell.png)

2 kittichai Git Bash (Windows)

![lc gitbash](./image/lc_gitbash.png)

3 piyakorn PuTTY (Windows)

![lc putty](./image/lc_putty.png)

4 mawin Termius (iOS)

![lc termius](./image/lc_termius.png)

## สมาชิกในกลุ่ม

## สมาชิกในกลุ่ม

| ลำดับ | ชื่อ-นามสกุล | รหัสนิสิต | Let's Collab |
| :---: | :--- | :---: | :--- |
| 1 | Supasin Khamphayae | 6730200359 | [Let's Collab](https://k400000.github.io/Lets-Collab) |
| 2 | Piyakorn Kachanont | 6730200227 | [Let's Collab](https://Shiseko.github.io/Lets-Collab) |
| 3 | Mawin Boonsri | 6730200308 | [Let's Collab](https://Mawinbosri.github.io/Lets-Collab) |
| 4 | Kittichai Kuljaruhiran | 6730200421 | [Let's Collab](https://kittikul00.github.io/Lets-Collab) |

