---
layout: section
---

# 3. Workflow: Local → Remote

---

# Git Workflow แบบเข้าใจง่าย

```mermaid {scale: 0.75}
sequenceDiagram
    participant W as 📁 Working Dir
    participant S as 📦 Staging Area
    participant L as 🏠 Local Repo
    participant R as ☁️ Remote Repo

    Note over W: แก้ไขไฟล์
    W->>S: git add .
    Note over S: เลือกไฟล์ที่จะ commit
    S->>L: git commit -m "msg"
    Note over L: บันทึกการเปลี่ยนแปลง
    L->>R: git push
    Note over R: อัพขึ้น GitHub
    R->>W: git pull
    Note over W: ดึง code ล่าสุดมา
```

---

# แต่ละขั้นตอนคืออะไร?

<v-clicks>

| ขั้นตอน | คำอธิบาย | เปรียบเทียบ |
|---------|----------|------------|
| **Working Directory** | โฟลเดอร์โปรเจคบนเครื่องเรา | 📝 กระดาษทด |
| **Staging Area** | เลือกไฟล์ที่พร้อมจะบันทึก | 📋 รายการที่จะส่ง |
| **Local Repository** | ประวัติ commit ทั้งหมดบนเครื่องเรา | 📚 สมุดบันทึก |
| **Remote Repository** | repo บน GitHub/GitLab | ☁️ backup บน cloud |

</v-clicks>

<div v-click class="mt-6 p-4 bg-yellow-900/30 rounded-lg">

**🤔 ทำไมต้องมี Staging Area?**

เพราะบางทีเราแก้หลายไฟล์ แต่อยาก commit แค่บางไฟล์ — Staging Area ให้เราเลือกได้ว่าจะ commit อะไรบ้าง

</div>

<!--
Staging area เป็น concept ที่สำคัญ
เปรียบเทียบกับการเลือกของที่จะใส่กล่อง ก่อนส่งไปรษณีย์
-->
