# คู่มือติดตั้ง Visual Studio Code สำหรับใช้งานร่วมกับ WSL2 บน Windows 11 Pro

คู่มือนี้อธิบายวิธีติดตั้งและตั้งค่า Visual Studio Code (VS Code) ให้ทำงานร่วมกับ Windows Subsystem for Linux (WSL2) โดยตรง เพื่อให้สามารถพัฒนาโปรแกรมภายใน Linux Environment ได้อย่างมีประสิทธิภาพ รองรับการใช้งานร่วมกับ Docker Engine, Git, Node.js, PHP, Python และเครื่องมือพัฒนาซอฟต์แวร์อื่น ๆ ที่ติดตั้งอยู่ภายใน WSL

---

## ขั้นที่ 1: ติดตั้ง Visual Studio Code

ดาวน์โหลดและติดตั้ง Visual Studio Code เวอร์ชันล่าสุดจากเว็บไซต์ทางการ

<https://code.visualstudio.com>

เมื่อติดตั้งเสร็จแล้ว ให้เปิดโปรแกรม VS Code ขึ้นมา

ตรวจสอบเวอร์ชัน:

```powershell
code --version
```

หากแสดงหมายเลขเวอร์ชัน แสดงว่าติดตั้งสำเร็จ

---

## ขั้นที่ 2: ติดตั้งส่วนเสริม WSL

เปิด VS Code

เลือกเมนู

```text
Extensions
```

หรือกด

```text
Ctrl + Shift + X
```

ค้นหาคำว่า

```text
WSL
```

ติดตั้ง Extension ดังนี้

```text
WSL
Publisher: Microsoft
```

เมื่อติดตั้งเสร็จแล้ว VS Code จะสามารถเชื่อมต่อกับ Linux ภายใน WSL ได้โดยตรง

---

## ขั้นที่ 3: ตรวจสอบการติดตั้ง WSL

เปิด PowerShell

ตรวจสอบรายการ WSL ที่ติดตั้ง

```powershell
wsl -l -v
```

ตัวอย่างผลลัพธ์

```text
NAME      STATE    VERSION
Ubuntu    Running  2
```

หาก VERSION เป็น 2 แสดงว่าใช้งาน WSL2 ได้ถูกต้อง

---

## ขั้นที่ 4: เปิด VS Code จากภายใน WSL

เปิด Ubuntu

ไปยังโฟลเดอร์โปรเจกต์

```bash
cd ~/projects
```

หรือ

```bash
cd ~/projects/my-project
```

จากนั้นสั่ง

```bash
code .
```

VS Code จะเปิดขึ้นบน Windows และเชื่อมต่อกับ Ubuntu โดยอัตโนมัติ

ครั้งแรกระบบจะติดตั้ง VS Code Server ภายใน WSL ให้โดยอัตโนมัติ

---

## ขั้นที่ 5: ตรวจสอบการเชื่อมต่อ WSL

หลังจาก VS Code เปิดขึ้นมา

ตรวจสอบบริเวณมุมล่างซ้ายของหน้าจอ

ควรแสดงข้อความ

```text
WSL: Ubuntu
```

หากปรากฏข้อความดังกล่าว แสดงว่า VS Code ทำงานภายใน WSL แล้ว

---

## ขั้นที่ 6: เปิด Terminal ภายใน VS Code

กด

```text
Ctrl + `
```

หรือเลือกเมนู

```text
Terminal → New Terminal
```

ตรวจสอบว่าเป็น Linux Shell

```bash
whoami
pwd
```

ตัวอย่างผลลัพธ์

```text
username
/home/username/projects/my-project
```

---

## ขั้นที่ 7: ติดตั้ง Extension ที่แนะนำสำหรับการพัฒนา

### GitHub Copilot

```text
GitHub Copilot
```

### Docker

```text
Docker
```

### PHP

```text
PHP Intelephense
```

### Laravel

```text
Laravel Extension Pack
```

### Vue.js

```text
Vue - Official (Volar)
```

### Oracle Database

```text
Oracle Developer Tools for VS Code
```

### Git

```text
GitLens
```

---

## ขั้นที่ 8: กำหนดตำแหน่งเก็บ Source Code

แนะนำให้เก็บโปรเจกต์ไว้ภายใน WSL

```bash
mkdir -p ~/projects
```

ตัวอย่างโครงสร้างโฟลเดอร์

```text
/home/username/projects
├── laravel-app
├── vue-app
├── docker-lab
└── ai-demo
```

ไม่แนะนำให้พัฒนาโปรเจกต์ผ่าน

```text
/mnt/c/
```

เนื่องจากมีประสิทธิภาพต่ำกว่าเมื่อใช้งานร่วมกับ Docker และระบบไฟล์ของ Linux

---

## ขั้นที่ 9: ทดสอบการใช้งานร่วมกับ Docker

ภายใน VS Code Terminal

ตรวจสอบ Docker

```bash
docker --version
docker compose version
```

ทดสอบ Container

```bash
docker run hello-world
```

หากทำงานสำเร็จ แสดงว่า VS Code สามารถใช้งาน Docker Engine ภายใน WSL ได้เรียบร้อย

---

## ขั้นที่ 10: ทดสอบการใช้งาน Git

ตรวจสอบเวอร์ชัน

```bash
git --version
```

ตรวจสอบ Repository

```bash
git status
```

หากไม่มีข้อผิดพลาด แสดงว่าระบบพร้อมสำหรับการพัฒนาโปรแกรม

---

## ขั้นที่ 11: ติดตั้งเครื่องมือสำหรับ Laravel และ Vue.js

### ติดตั้ง Node.js

แนะนำให้ติดตั้งผ่าน NVM

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
```

ตรวจสอบ NVM

```bash
nvm --version
```

ติดตั้ง Node.js เวอร์ชัน LTS

```bash
nvm install --lts
nvm use --lts
```

ตรวจสอบเวอร์ชัน

```bash
node -v
npm -v
```

### ติดตั้ง Composer

```bash
sudo apt install composer -y
```

ตรวจสอบเวอร์ชัน

```bash
composer --version
```

### สร้าง Laravel Project

```bash
composer create-project laravel/laravel my-app
```

เปิดโปรเจกต์

```bash
cd my-app
code .
```

---

## ขั้นที่ 12: การอัปเดต VS Code

VS Code บน Windows จะอัปเดตอัตโนมัติ

สำหรับ VS Code Server ภายใน WSL จะอัปเดตตามเวอร์ชันของ VS Code โดยอัตโนมัติเมื่อเปิดใช้งาน

ตรวจสอบเวอร์ชัน

```powershell
code --version
```

---

## สรุปคำสั่งตรวจสอบทั้งระบบ

```bash
code .
```

```bash
docker --version
```

```bash
docker compose version
```

```bash
docker run hello-world
```

```bash
git --version
```

```bash
node -v
```

```bash
npm -v
```

```bash
composer --version
```

```bash
pwd
```

```bash
whoami
```

หากทุกคำสั่งทำงานได้ตามปกติ แสดงว่า Visual Studio Code เชื่อมต่อกับ WSL2 และพร้อมสำหรับการพัฒนาโปรแกรมร่วมกับ Docker Engine, Laravel, Vue.js และเครื่องมือพัฒนาซอฟต์แวร์อื่น ๆ ได้อย่างสมบูรณ์
