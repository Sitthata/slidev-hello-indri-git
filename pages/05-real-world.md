---
layout: section
---

# 5. Real World Workflow

### Single Branch vs Feature Branch

---

# Single Branch Workflow 🌿

### เหมาะกับทีม 1-3 คน / โปรเจคเล็ก

```mermaid {scale: 1.9}
gitGraph
    commit id: "init project"
    commit id: "feat: add homepage"
    commit id: "feat: add navbar"
    commit id: "style: update colors"
    commit id: "fix: navbar link"
    commit id: "feat: add footer"
```

<v-clicks>

- ทุกคนทำงานบน **main branch เดียว**
- **เร็ว ง่าย ไม่ซับซ้อน** — ไม่ต้อง merge, ไม่ต้อง PR
- เหมาะกับทีมเล็ก ที่ communicate กันตลอด

</v-clicks>

---
zoom: 0.80
---

# Single Branch: วิธีทำงาน

<div class="text-lg">

```mermaid {scale: 0.7}
sequenceDiagram
    participant You as 🧑‍💻 เรา
    participant Local as 🏠 Local
    participant Remote as ☁️ GitHub

    Note over You: เริ่มทำงาน
    You->>Local: git pull --rebase
    Note over Local: ดึง code ล่าสุดก่อน!
    You->>You: ✏️ เขียน code
    You->>Local: git add .
    You->>Local: git commit -m "feat: ..."
    You->>Remote: git push
    Note over Remote: ✅ เสร็จ!
```

</div>

<div v-click class="mt-2 p-4 bg-red-900/30 rounded-lg">

### ⚠️ กฎเหล็ก: `git pull --rebase` ก่อนทำงานทุกครั้ง!

ถ้าไม่ pull ก่อน → code ของเราจะชนกับคนอื่น → **conflict** 💥

</div>

<!--
Demo: เปิด terminal แล้วแสดง flow จริง
git pull --rebase → แก้ไฟล์ → git add → git commit → git push
-->

---
zoom: 0.75
---

# git pull --rebase คืออะไร?

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

### `git pull` (ธรรมดา)

```mermaid {scale: 1.5}
gitGraph
    commit id: "A"
    commit id: "B"
    branch origin/main
    commit id: "C (คนอื่น)"
    checkout main
    commit id: "D (เรา)"
    merge origin/main id: "merge commit"
```

</div>

<div v-click>

### `git pull --rebase` ✅

```mermaid {scale: 1.5}
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C (คนอื่น)"
    commit id: "D (เรา)"
```

ย้าย commit ของเราไปต่อท้าย
ประวัติเรียบง่าย สะอาด 🧹

</div>

</div>

<div v-click class="mt-4 p-3 bg-green-900/30 rounded-lg text-center">
💡 ใช้ <code>git pull --rebase</code> เป็นค่า default ไปเลย!

```bash
git config --global pull.rebase true
```

</div>
