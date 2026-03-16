---
layout: section
---

# 4. Command Cheatsheet

---

# เริ่มต้นใช้งาน

<div class="grid grid-cols-2 gap-6">

<div>

### สร้าง Repo ใหม่

```bash
# สร้าง repo ใหม่ในโฟลเดอร์ปัจจุบัน
git init

# clone repo จาก GitHub
git clone <url>
```

</div>

<div>

### ดูสถานะ

```bash
# ดูว่ามีไฟล์อะไรเปลี่ยนบ้าง
git status

# ดูประวัติ commit
git log --oneline
```

</div>

</div>

<div v-click class="mt-6 p-4 bg-blue-900/30 rounded-lg">

### 💡 Tip: ตั้งค่าครั้งแรก

```bash
git config --global user.name "ชื่อเรา"
git config --global user.email "email@example.com"
```

</div>

---

# Flow หลัก: Add → Commit → Push

```bash
# 1. ดูว่ามีอะไรเปลี่ยน
git status

# 2. เพิ่มไฟล์เข้า staging (เลือกเฉพาะไฟล์)
git add index.html
git add style.css

# หรือเพิ่มทั้งหมด
git add .

# 3. Commit พร้อมข้อความอธิบาย
git commit -m "feat: เพิ่มหน้า login"

# 4. Push ขึ้น remote
git push
```

<div v-click class="mt-4 p-3 bg-green-900/30 rounded-lg text-center text-lg">
🔁 <code>git add</code> → <code>git commit</code> → <code>git push</code> — จำ 3 ขั้นตอนนี้ไว้!
</div>

---
zoom: 0.90
---

# Commit Message ที่ดี 📝

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

### ❌ Commit message แย่ๆ

```
git commit -m "fix"
git commit -m "update"
git commit -m "asdfgh"
git commit -m "อัพเดท"
git commit -m "แก้แล้ว"
```

</div>

<div>

### ✅ Commit message ดีๆ

```
git commit -m "feat: เพิ่มหน้า login"
git commit -m "fix: แก้ปุ่ม submit กดไม่ได้"
git commit -m "style: ปรับสี navbar"
git commit -m "refactor: แยก component header"
git commit -m "docs: เพิ่ม README"
```

</div>

</div>

<v-click>

### 📌 Prefix ที่ใช้บ่อย

| Prefix | ใช้เมื่อ | ตัวอย่าง |
|--------|---------|---------|
| `feat:` | เพิ่ม feature ใหม่ | `feat: เพิ่มระบบ search` |
| `fix:` | แก้ bug | `fix: แก้วันที่แสดงผิด` |
| `style:` | แก้ CSS / UI | `style: ปรับขนาด font` |
| `refactor:` | ปรับโครงสร้าง code | `refactor: แยกไฟล์ utils` |
| `docs:` | แก้ docs / README | `docs: เพิ่มวิธี setup` |

</v-click>

<!--
ย้ำว่า commit message สำคัญมาก
อนาคตเราจะต้องย้อนกลับมาอ่าน
เปรียบเทียบกับการจด note ถ้าจดมั่วๆ กลับมาอ่านไม่รู้เรื่อง
-->

---

# คำสั่ง Branch

```bash
# ดู branch ทั้งหมด
git branch

# สร้าง branch ใหม่และสลับไป
git switch -c feature/login

# สลับ branch
git switch main
git switch feature/login

# ดึง code ล่าสุดจาก remote (แบบ rebase)
git pull --rebase

# merge branch เข้า main
git switch main
git merge feature/login
```

<div v-click class="mt-4 p-3 bg-cyan-900/30 rounded-lg">

💡 **`git switch`** vs **`git checkout`** — ใช้ `switch` ดีกว่า เพราะออกแบบมาเพื่อการสลับ branch โดยเฉพาะ ส่วน `checkout` ทำได้หลายอย่างเกินไป ทำให้สับสน

</div>
