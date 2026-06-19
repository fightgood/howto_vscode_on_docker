# คู่มือติดตั้ง VS Code และเชื่อมต่อกับ WSL2

ต่อเนื่องจากการติดตั้ง WSL2 + Docker Engine คู่มือนี้จะติดตั้ง VS Code บน Windows แล้วเชื่อมให้ทำงานกับโปรเจกต์ที่อยู่ใน WSL ได้โดยตรง

---

## ขั้นที่ 1: ติดตั้ง VS Code บน Windows

**วิธีที่ 1 — ผ่าน winget (เร็วสุด)**

เปิด PowerShell แล้วรัน:

```powershell
winget install -e --id Microsoft.VisualStudioCode
```

**วิธีที่ 2 — ดาวน์โหลดจากเว็บ**

ไปที่ https://code.visualstudio.com/ แล้วดาวน์โหลดตัวติดตั้งสำหรับ Windows

ระหว่างติดตั้งให้ติ๊กเลือกตัวเลือกเหล่านี้ (ปกติจะถูกเลือกไว้ให้แล้ว):

- Add to PATH
- Register Code as an editor for supported file types
- Add "Open with Code" action to context menu

---

## ขั้นที่ 2: ติดตั้ง Extension สำหรับ WSL

เปิด VS Code แล้วกด `Ctrl+Shift+X` เพื่อเปิดแท็บ Extensions ค้นหา **WSL** แล้วติดตั้งตัวที่ชื่อ **WSL** (publisher: Microsoft)

หรือติดตั้งผ่าน command line ก็ได้:

```powershell
code --install-extension ms-vscode-remote.remote-wsl
```

---

## ขั้นที่ 3: เชื่อมต่อ VS Code กับ WSL

มี 2 วิธีให้เลือก:

**วิธีที่ 1 — เปิดจาก terminal ของ WSL (แนะนำ)**

ในเทอร์มินัล Ubuntu (WSL) ให้ `cd` ไปที่โฟลเดอร์โปรเจกต์ก่อน แล้วพิมพ์:

```bash
cd ~/projects/your-project
code .
```

VS Code จะเปิดขึ้นมาพร้อมเชื่อมต่อกับ WSL โดยอัตโนมัติ จะเห็นป้ายสีเขียวมุมล่างซ้ายเขียนว่า **WSL: Ubuntu**

**วิธีที่ 2 — เปิดจาก VS Code เอง**

กด `Ctrl+Shift+P` พิมพ์ `WSL: Connect to WSL` แล้ว Enter จากนั้นเลือก **Open Folder** เพื่อเลือกโปรเจกต์ในฝั่ง WSL

> ข้อสำคัญ: เก็บโปรเจกต์ไว้ใน path ของ WSL (เช่น `/home/username/projects/...`) อย่าเปิดผ่าน `/mnt/c/...` เพราะ performance ของการอ่าน/เขียนไฟล์และการ build จะช้ากว่ามาก

---

## ขั้นที่ 4: ติดตั้ง Extension สำหรับ Docker

เนื่องจากเพิ่งตั้ง Docker Engine ไว้ใน WSL ติดตั้ง extension **Docker** (publisher: Microsoft) เพื่อดูสถานะ container/image ผ่านหน้า VS Code ได้:

```powershell
code --install-extension ms-azuretools.vscode-docker
```

> หมายเหตุ: extension ที่ทำงานกับไฟล์/process ฝั่ง WSL (เช่น Docker, PHP, Python) ต้องติดตั้งซ้ำอีกครั้ง **ตอนที่เชื่อมต่อ WSL อยู่แล้ว** เพราะ VS Code แยก extension ของฝั่ง Windows (local) กับฝั่ง WSL (remote) ออกจากกัน วิธีเช็คคือเปิด Extensions panel ตอนเชื่อม WSL แล้วดูว่ามีปุ่ม "Install in WSL: Ubuntu" ขึ้นมาหรือไม่ ถ้ามีให้กดติดตั้งอีกรอบ

---

## ขั้นที่ 5: Extension แนะนำสำหรับ stack ที่ใช้งาน (PHP Laravel, Vue, Python, Oracle)

ติดตั้งตอนเชื่อมต่อ WSL อยู่ (เพื่อให้ทำงานกับโค้ดในฝั่ง WSL ได้เต็มที่):

| Extension | Publisher | ใช้สำหรับ |
|---|---|---|
| PHP Intelephense | bmewburn | PHP intelligence/autocomplete |
| Laravel Extra Intellisense | amiralizadeh9480 | Laravel route/view/config autocomplete |
| Laravel Blade Snippets | onecentlin | Syntax highlight ไฟล์ .blade.php |
| Vue - Official | Vue | Vue 3 + TypeScript support (ตัวที่มาแทน Vetur) |
| Python | Microsoft | Python language support |
| Pylance | Microsoft | Python type checking/autocomplete |
| Oracle Developer Tools | Oracle | เชื่อมต่อ/query Oracle DB ในตัว VS Code |
| GitLens | GitKraken | ดู history/blame ของ git |

ติดตั้งทีเดียวผ่าน command line:

```bash
code --install-extension bmewburn.vscode-intelephense-client
code --install-extension amiralizadeh9480.laravel-extra-intellisense
code --install-extension onecentlin.laravel-blade
code --install-extension Vue.volar
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension Oracle.oracledevtools
code --install-extension eamodio.gitlens
```

> รันคำสั่งชุดนี้ตอนที่ VS Code เชื่อมต่อกับ WSL อยู่แล้ว (terminal ใน VS Code จะเป็น terminal ของ WSL โดยอัตโนมัติ) extension จะถูกติดตั้งฝั่ง WSL ให้เลย

---

## ขั้นที่ 6: ตรวจสอบว่าเชื่อมต่อสมบูรณ์

เปิด terminal ใน VS Code (`` Ctrl+` ``) ควรเห็น prompt เป็นของ WSL (เช่น `username@hostname:~/projects$`) ไม่ใช่ PowerShell ลองรันคำสั่งทดสอบ:

```bash
docker --version
php -v
python3 --version
```

ถ้าทุกคำสั่งทำงานได้ใน terminal ของ VS Code แสดงว่า VS Code เชื่อมกับ WSL และพร้อมใช้งานเต็มรูปแบบแล้ว
