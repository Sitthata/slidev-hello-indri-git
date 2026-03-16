---
layout: section
---

# 8. 🛠️ Workshop Activity

---

# 🛠️ Workshop: Setup

<v-clicks>

### 👥 จับกลุ่ม 3-4 คน

### 📋 ขั้นตอน Setup

1. **คนที่ 1** สร้าง repo เปล่าบน GitHub (public)
2. เปิด terminal แล้ว clone repo ลงเครื่อง

```bash
git clone <url ของ repo ที่สร้าง>
cd <ชื่อ repo>
```

3. สมาชิกที่เหลือ **clone repo เดียวกัน**
4. 📎 ตัวอย่าง repo: [hello-indri-git-workshop](https://github.com/Sitthata/hello-indri-git-workshop)

</v-clicks>

<div v-click class="mt-4 p-3 bg-yellow-900/30 rounded-lg text-center">
⏰ ใช้เวลา setup ไม่เกิน <strong>3 นาที</strong> — ถ้าติดปัญหายกมือถาม!
</div>

---
zoom: 0.85
---

# Task 1: คนละไฟล์ ⏰ 10 นาที

### สร้างโฟลเดอร์ `my-team/` แล้วให้แต่ละคนสร้างไฟล์ของตัวเอง

<br>

**โครงสร้างที่ต้องการ:**

```
my-team/
├── first.md
├── gun.md
└── mogun.md
```

**Template** — แต่ละคนสร้างไฟล์ `.md` ชื่อตัวเอง:

```md
# ชื่อเล่น

- Role: ตำแหน่งในทีม
- Hobby: งานอดิเรก
- Fun Fact: เรื่องสนุกเกี่ยวกับตัวเอง
```

---
zoom: 0.82
---

# Task 1: ขั้นตอน

<v-clicks>

### สมาชิกคนที่ 1

```bash
mkdir my-team
git add .
git commit -m "feat: create my-team folder"
git push
```

### สมาชิกคนที่ 2, 3, 4 (ทำทีละคน)

```bash
git pull --rebase
```

สร้างไฟล์ `.md` ของตัวเอง ใน `my-team/`

```bash
git add my-team/ชื่อเรา.md
git commit -m "feat: add ชื่อเรา profile"
git push
```

### สมาชิกทุกคน — pull มาดูผลลัพธ์

```bash
git pull --rebase
```

</v-clicks>

---
layout: center
---

# 💡 Task 1: Insight

<div class="text-xl mt-8 p-6 bg-green-900/30 rounded-xl text-center">

<v-clicks>

ทำงาน**คนละไฟล์** = ไม่มี conflict เลย ✅

<br>

เพราะ Git track การเปลี่ยนแปลง**ระดับไฟล์**

<br>

ถ้าไม่แก้ไฟล์เดียวกัน → **ไม่มีทาง conflict**

</v-clicks>

</div>

<div v-click class="mt-6 p-4 bg-blue-900/30 rounded-lg text-center text-lg">
🎯 ในทีมจริง — พยายาม<strong>แบ่งงานตามไฟล์</strong> จะช่วยลด conflict ได้เยอะ
</div>

---

# Task 2: ไฟล์เดียวกัน... มาลุ้นกัน 🔥 ⏰ 10 นาที

### สร้างไฟล์ `my-favorite.md` ที่ root ของ repo

<br>

**คนที่ 1** สร้างไฟล์นี้แล้ว push:

```md
# My Favorite

---
name: first
genre: game
my favorite: Roblox
```

<div v-click class="mt-4 p-4 bg-red-900/30 rounded-lg">

### 🔥 กติกา

- ทุกคนต้องเพิ่มข้อมูลของตัวเองต่อท้ายใน **ไฟล์เดียวกัน**
- **ห้ามคุยกัน** ว่าใครจะ push ก่อน
- ทุกคน pull → แก้ไฟล์ → commit → push **พร้อมกัน!**

</div>

<div v-click class="mt-2 text-center text-lg opacity-70">
เตรียมรับ conflict... 3... 2... 1... GO! 🚀
</div>

---
zoom: 0.85
---

# Task 2: ขั้นตอน

<v-clicks>

### ทุกคนทำพร้อมกัน!

**Step 1:** Pull code ล่าสุด

```bash
git pull --rebase
```

**Step 2:** เปิด `my-favorite.md` แล้วเพิ่มข้อมูลตัวเอง

```md
---
name: ชื่อเรา
genre: ประเภทที่ชอบ (game / music / movie / anime ฯลฯ)
my favorite: ชื่อเรื่องที่ชอบ
```

**Step 3:** Commit & Push

```bash
git add my-favorite.md
git commit -m "feat: add ชื่อเรา favorite"
git push
```

</v-clicks>

<div v-click class="mt-4 p-3 bg-red-900/40 rounded-lg text-center text-lg">
⚡ คนแรกจะ push ผ่าน... คนที่เหลือ <strong>โชคดีนะ</strong> 💥
</div>

---
layout: center
---

# 💥 เกิดอะไรขึ้น?

<div class="mt-6">

```bash
git push
# ❌ rejected — คนอื่น push ไปก่อนแล้ว!

git pull --rebase
# ⚠️ CONFLICT in my-favorite.md
```

</div>

<div v-click class="mt-6 p-4 bg-yellow-900/30 rounded-lg text-lg">

เปิดไฟล์จะเห็นแบบนี้:

<pre class="mt-2 p-3 bg-black/40 rounded text-sm font-mono">
&lt;&lt;&lt;&lt;&lt;&lt;&lt; HEAD
name: gun
genre: music
my favorite: Ed Sheeran - Shape of You
=======
name: mogun
genre: movie
my favorite: Your Name
&gt;&gt;&gt;&gt;&gt;&gt;&gt; xxxxxxx
</pre>

</div>

<div v-click class="mt-4 text-center text-xl">
😱 อย่าตกใจ! นี่คือ <strong>merge conflict</strong> — มาเรียนรู้วิธีแก้กัน
</div>

---
layout: center
---

# 🤝 ทางออก: คุยกัน + ผลัดกัน push

<div class="mt-6 p-6 bg-green-900/30 rounded-xl">

<v-clicks>

### 1. 💬 คุยกับทีม — ตกลงลำดับก่อน

"ใครจะ push ก่อน? คนที่ 1 → 2 → 3 → 4"

### 2. 🔄 ทำทีละคน

```bash
git pull --rebase        # ดึง code ล่าสุด
# ✏️ แก้ไฟล์ เพิ่มข้อมูลของเรา
git add my-favorite.md
git commit -m "feat: add ชื่อเรา favorite"
git push                 # push เสร็จ → คนถัดไปเริ่ม
```

### 3. 🔁 คนถัดไป pull แล้วทำซ้ำ

</v-clicks>

</div>

<div v-click class="mt-4 p-3 bg-purple-900/30 rounded-lg text-center text-lg">
🎯 <strong>Single Branch Workflow = ผลัดกัน push ทีละคน</strong>
</div>

---
layout: center
---

# 📝 สรุป Workshop

<br>

<v-clicks>

| | Task 1 | Task 2 |
|--|:---:|:---:|
| **แก้ไฟล์** | คนละไฟล์ | ไฟล์เดียวกัน |
| **Conflict** | ❌ ไม่มี | ✅ มีแน่นอน |
| **วิธีแก้** | ไม่ต้องแก้ | คุยกัน + ผลัดกัน |

</v-clicks>

<div v-click class="mt-8 p-4 bg-green-900/30 rounded-lg text-center text-xl">
🏆 <strong>แบ่งงานตามไฟล์</strong> ลด conflict | <strong>คุยกัน + ผลัดกัน push</strong> แก้ conflict
</div>

---
layout: center
---

# ❓ มีคำถามอะไรไหม?

<br>

<div class="text-lg opacity-50">
"ถ้ายังไม่เคย push code ชนกับเพื่อน... แสดงว่ายังไม่ได้ทำงานเป็นทีมจริงๆ" 😄
</div>
