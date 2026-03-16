---
layout: section
---

# 6. เมื่อไหร่ควรใช้ Feature Branch?

---
zoom: 0.82
---

# Feature Branch Workflow 🌳

### เมื่อต้องทำ feature ที่ซับซ้อน

```mermaid {scale: 1.5}
gitGraph
    commit id: "init"
    commit id: "feat: homepage"
    branch feature/auth
    commit id: "feat: login form"
    commit id: "feat: validation"
    commit id: "feat: API connect"
    checkout main
    commit id: "fix: typo"
    merge feature/auth id: "merge auth ✅"
    commit id: "style: update"
```

<v-clicks>

- ใช้เมื่อ feature **ใช้เวลาทำมากกว่า 1 commit**
- แยกออกไปทำเพื่อ**ไม่รบกวน main branch**
- ทำเสร็จแล้วค่อย **merge กลับ** (หรือเปิด Pull Request)
- ตัวอย่าง: ระบบ login, ระบบ payment, redesign หน้าใหม่

</v-clicks>

---
zoom: 0.8
---

# เมื่อไหร่ใช้ Single vs Feature Branch?

<div class="mt-6">

| | Single Branch | Feature Branch |
|--|:---:|:---:|
| **ขนาดทีม** | 1-3 คน | 3+ คน |
| **ความซับซ้อน** | feature เล็กๆ | feature ใหญ่ |
| **เวลาทำ** | ไม่กี่ชั่วโมง | 1-2 วัน |
| **ความเร็ว** | ⚡ เร็วมาก | 🐢 ช้ากว่า |
| **ความปลอดภัย** | ⚠️ ต่ำกว่า | ✅ สูง |
| **Code Review** | ไม่ค่อยมี | ✅ ผ่าน PR |

</div>

<div v-click class="mt-6 p-4 bg-yellow-900/30 rounded-lg text-center text-lg">

🎯 **เริ่มต้นด้วย Single Branch** → พอโปรเจคโตขึ้น ค่อยเปลี่ยนเป็น Feature Branch

</div>

---
---

# เมื่อไหร่ใช้ Single vs Feature Branch?

<div class="mt-6">

| | Single Branch | Feature Branch |
|--|:---:|:---:|
| **ขนาดทีม** | 1-3 คน | 3+ คน |
| **ความซับซ้อน** | feature เล็กๆ | feature ใหญ่ |
| **เวลาทำ** | ไม่กี่ชั่วโมง | 1-2 วัน |
| **ความเร็ว** | ⚡ เร็วมาก | 🐢 ช้ากว่า |
| **ความปลอดภัย** | ⚠️ ต่ำกว่า | ✅ สูง |
| **Code Review** | ไม่ค่อยมี | ✅ ผ่าน PR |

</div>

<div v-click class="mt-6 p-4 bg-yellow-900/30 rounded-lg text-center text-lg">

🎯 **เริ่มต้นด้วย Single Branch** → พอโปรเจคโตขึ้น ค่อยเปลี่ยนเป็น Feature Branch

</div>

---
--

# เมื่อไหร่ใช้ Single vs Feature Branch?

<div class="mt-6">

| | Single Branch | Feature Branch |
|--|:---:|:---:|
| **ขนาดทีม** | 1-3 คน | 3+ คน |
| **ความซับซ้อน** | feature เล็กๆ | feature ใหญ่ |
| **เวลาทำ** | ไม่กี่ชั่วโมง | 1-2 วัน |
| **ความเร็ว** | ⚡ เร็วมาก | 🐢 ช้ากว่า |
| **ความปลอดภัย** | ⚠️ ต่ำกว่า | ✅ สูง |
| **Code Review** | ไม่ค่อยมี | ✅ ผ่าน PR |

</div>

<div v-click class="mt-6 p-4 bg-yellow-900/30 rounded-lg text-center text-lg">

🎯 **เริ่มต้นด้วย Single Branch** → พอโปรเจคโตขึ้น ค่อยเปลี่ยนเป็น Feature Branch

</div>

---


# เมื่อไหร่ใช้ Single vs Feature Branch?

<div class="mt-6">

| | Single Branch | Feature Branch |
|--|:---:|:---:|
| **ขนาดทีม** | 1-3 คน | 3+ คน |
| **ความซับซ้อน** | feature เล็กๆ | feature ใหญ่ |
| **เวลาทำ** | ไม่กี่ชั่วโมง | 1-2 วัน |
| **ความเร็ว** | ⚡ เร็วมาก | 🐢 ช้ากว่า |
| **ความปลอดภัย** | ⚠️ ต่ำกว่า | ✅ สูง |
| **Code Review** | ไม่ค่อยมี | ✅ ผ่าน PR |

</div>

<div v-click class="mt-6 p-4 bg-yellow-900/30 rounded-lg text-center text-lg">

🎯 **เริ่มต้นด้วย Single Branch** → พอโปรเจคโตขึ้น ค่อยเปลี่ยนเป็น Feature Branch

</div>

---

# เมื่อไหร่ใช้ Single vs Feature Branch?

<div class="mt-6">

| | Single Branch | Feature Branch |
|--|:---:|:---:|
| **ขนาดทีม** | 1-3 คน | 3+ คน |
| **ความซับซ้อน** | feature เล็กๆ | feature ใหญ่ |
| **เวลาทำ** | ไม่กี่ชั่วโมง | 1-2 วัน |
| **ความเร็ว** | ⚡ เร็วมาก | 🐢 ช้ากว่า |
| **ความปลอดภัย** | ⚠️ ต่ำกว่า | ✅ สูง |
| **Code Review** | ไม่ค่อยมี | ✅ ผ่าน PR |

</div>

<div v-click class="mt-6 p-4 bg-yellow-900/30 rounded-lg text-center text-lg">

🎯 **เริ่มต้นด้วย Single Branch** → พอโปรเจคโตขึ้น ค่อยเปลี่ยนเป็น Feature Branch

</div>
