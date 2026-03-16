---
layout: section
---

# 2. Git vs GitHub

---
layout: two-cols
---

# Git vs GitHub

<div class="mt-4">

### Git (เครื่องมือ)

<v-clicks>

- ทำงานบน **local** เครื่องตัวเอง
- **ไม่ต้องต่อ internet**
- เป็น command-line tool
- ติดตั้งบนเครื่องเรา

</v-clicks>

</div>

::right::

<div class="mt-16">

### GitHub (platform)

<v-clicks>

- **Remote** server เก็บ code online
- ต้อง**ต่อ internet**
- เป็น website + เครื่องมือทำงานร่วมกัน
- มีคู่แข่ง: **GitLab**, **Bitbucket**

</v-clicks>

</div>

---

# ความสัมพันธ์ Git ↔ GitHub

```mermaid {scale: 0.75}
graph LR
    subgraph "💻 เครื่องเรา (Local)"
        A[Working Directory] -->|git add| B[Staging Area]
        B -->|git commit| C[Local Repository]
    end
    subgraph "☁️ GitHub (Remote)"
        D[Remote Repository]
    end
    C -->|git push| D
    D -->|git pull| A

    style A fill:#6272a4,stroke:#f8f8f2,color:#f8f8f2
    style B fill:#ffb86c,stroke:#f8f8f2,color:#282a36
    style C fill:#50fa7b,stroke:#f8f8f2,color:#282a36
    style D fill:#ff79c6,stroke:#f8f8f2,color:#282a36
```

<div v-click class="mt-4 p-3 bg-purple-900/30 rounded-lg text-center">
🎯 <strong>Git</strong> = เครื่องมือบนเครื่องเรา | <strong>GitHub</strong> = ที่เก็บ code บน cloud
</div>

<!--
เน้นว่า Git ทำงาน offline ได้
GitHub เป็นแค่ "หนึ่งใน" remote server
-->
