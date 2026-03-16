---
layout: section
---

# 7. ⚠️ Pitfall: Feature Branch

---
zoom: 0.78
---

# Feature Branch ไม่ควรอยู่นานเกิน 1-2 วัน!

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### ❌ Branch อยู่นาน = หายนะ

```mermaid {scale: 0.55}
gitGraph
    commit id: "start"
    branch feature/big-change
    commit id: "day 1"
    checkout main
    commit id: "fix A"
    commit id: "fix B"
    checkout feature/big-change
    commit id: "day 2"
    checkout main
    commit id: "refactor X"
    commit id: "feat Y"
    checkout feature/big-change
    commit id: "day 5"
    commit id: "day 7..."
    checkout main
    merge feature/big-change id: "💥 CONFLICT!"
```

</div>

<div>

### ❓ ทำไม?

<v-clicks>

- Main branch เปลี่ยนไปเยอะแล้ว
- Code ของเราอ้างอิงของเก่า
- **Merge conflict** เยอะมาก 💥
- แก้ conflict ยิ่งนาน ยิ่งเสี่ยง bug
- เสียเวลา review code ที่ยาวเกิน

</v-clicks>

</div>

</div>

---
zoom: 0.82
---

# วิธีป้องกัน Conflict

<v-clicks>

### 1. 🔄 Pull จาก main บ่อยๆ

```bash
git switch feature/my-feature
git pull origin main --rebase
```

### 2. ⏰ จำกัดเวลา branch ไม่เกิน 1-2 วัน

ถ้า feature ใหญ่ → แตกเป็น **sub-task** เล็กๆ แล้ว merge ทีละส่วน

### 3. 💬 คุยกับทีมว่าใครทำอะไร

หลีกเลี่ยงแก้ไฟล์เดียวกันพร้อมกัน

### 4. 📏 Keep it small

Pull Request ที่ดี = **ไม่เกิน 200-300 บรรทัด**

</v-clicks>

<div v-click class="mt-4 p-3 bg-red-900/30 rounded-lg text-center">
🚨 <strong>ยิ่ง branch อยู่นาน ยิ่ง merge ยาก — แตก task เล็กๆ แล้ว merge บ่อยๆ!</strong>
</div>
