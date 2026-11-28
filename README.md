# CE SSRU Web UI Motion & Stylesheets

Stylesheets สำหรับเพิ่ม UI Motion และ Animation ให้กับเว็บไซต์สาขาวิชาวิศวกรรมคอมพิวเตอร์ มหาวิทยาลัยราชภัฏสวนสุนันทา (CE | SSRU)

## การใช้งานผ่าน jsDelivr CDN

### 1. Navbar (`ce-navbar.css`)
Dropdown UI Motion แบบ **Tile-Wave Build & Break Apart** (แผงเมนูประกอบร่างจากแผ่นไทล์ 3 มิติเป็นระลอกคลื่นตอนเปิด ทั้งเมนูคอลัมน์เดียวและเมกะเมนู 2 คอลัมน์แบบคลื่นทแยงมุม แล้วแตกกระจายออกเป็นระลอกย้อนกลับตอนปิด) ด้วย Pure CSS ปลอดภัยต่อ Froala CMS และรองรับ `prefers-reduced-motion`
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.2.2/ce-navbar.css" rel="stylesheet">
```

### 2. หน้างานประชุมวิชาการระดับชาติ (`page/ce-conf-national.css`)
รองรับทั้งเวอร์ชันภาษาไทย (`.ce-conf-wrap`) และเวอร์ชันภาษาอังกฤษ (`.ce-conf-wrap.ce-conf-en`)
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.0.3/page/ce-conf-national.css" rel="stylesheet">
```

### 3. หน้างานประชุมวิชาการระดับนานาชาติ (`page/ce-conf-international.css`)
รองรับทั้งเวอร์ชันภาษาไทย (`.ce-intl-wrap`) และเวอร์ชันภาษาอังกฤษ (`.ce-intl-wrap.ce-intl-en`)
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.0.4/page/ce-conf-international.css" rel="stylesheet">
```

### 4. หน้าข่าวสารและกิจกรรม (`news/ce-news.css`)
รองรับการแสดงผลอีโมจิผ่าน CSS Unicode (`@charset "UTF-8"`) เพื่อเลี่ยงปัญหา CMS/Froala ตัดอิโมจิเป็น `???` พร้อม UI Motion และ Pure-CSS `<details>` Lightbox ที่ไม่พึ่ง `#hash` (รองรับเว็บที่มี `<base href="...">`)
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.0.7/news/ce-news.css" rel="stylesheet">
```

### 5. หน้าคู่มือนักศึกษาใหม่ (`event/ce-handbook.css`)
แสดงรายการคู่มือนักศึกษาใหม่ ประจำปีการศึกษา 2562–2569 พร้อม motion ระหว่างเลือกปีการศึกษา, ป้าย `NEW` สำหรับฉบับล่าสุด และไอคอนผ่าน CSS Unicode
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.0.8/event/ce-handbook.css" rel="stylesheet">
```

### 6. หน้ากิจกรรมสาขาวิชาและประกาศกิจกรรมวิชาการ (`page/ce-activities.css`)
รองรับทั้งเวอร์ชันภาษาไทย (`.ce-act-wrap`) และเวอร์ชันภาษาอังกฤษ (`.ce-act-wrap.ce-act-en`) แบ่งออกเป็น 2 ส่วนหลัก ได้แก่ **กิจกรรมภายในสาขาที่กำลังจะเกิดขึ้น** (แบบ Calendar Date Block + `<details>` ขยายดูรายละเอียดกำหนดการและสถานที่) และ **ประกาศกิจกรรมวิชาการ** ประจำปีการศึกษา 2566–2569 โดยเปิดแสดงปีการศึกษาล่าสุด (2569) อัตโนมัติ และซ่อนปีการศึกษาก่อนหน้า (2568–2566) ไว้ใน `<details>` accordion พร้อม UI motion, ไอคอนผ่าน CSS SVG mask (ปลอดภัยต่อ Froala CMS) และเชื่อมต่อทั้งหมดผ่าน `https://`
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.0/page/ce-activities.css" rel="stylesheet">
```

### 7. หน้าสถานที่ฝึกประสบการณ์วิชาชีพ (`page/ce-intern.css`)
ออกแบบใหม่สำหรับ CMS/Froala พร้อมคลังไอคอนองค์กร 39 แห่ง (`page/intern-icons/`), Dual-Row Marquee Motion แสดงโลโก้และชื่อสถานประกอบการใน Section แรก, ตารางรายละเอียดที่อยู่และเบอร์โทรคลิกโทรออกได้ใน Section ถัดมา และ Scroll-Driven Reveal Animation (`animation-timeline: view()`) แสดงผลทีละ Section เมื่อเลื่อนเมาส์ โดยโหลดไอคอนทั้งหมดผ่าน CSS เพื่อคุมขนาด HTML ให้ปลอดภัยต่อขีดจำกัด `TEXT` (64KB) ของฐานข้อมูล CMS และเชื่อมต่อทั้งหมดผ่าน `https://`
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.2/page/ce-intern.css" rel="stylesheet">
```

### 8. แบนเนอร์หน้าแรก: สถานที่ฝึกประสบการณ์วิชาชีพ (`banner_intern_2066x761.png`)
แบนเนอร์ขนาด `2066 × 761 px` (`72 DPI`) สำหรับสไลด์หน้าแรก (`home_updated_20261121.txt`) เชื่อมต่อไปยังหน้า `/page/intern` วางต่อท้ายสไลด์ `เปิดรับสมัครรอบ Portfolio`
```html
<img src="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.3/banner_intern_2066x761.png" alt="สถานที่ฝึกประสบการณ์วิชาชีพ">
```

### 9. ระบบยืม–คืนอุปกรณ์ IoT (`page/borrow-app.html`, `page/ce-borrow.css`, `page/ce-borrow.js`)
ออกแบบใหม่ทั้งระบบสำหรับ CMS/Froala โดยรันหน้าแอปผ่าน **GitHub Pages (`https://kchayta32.github.io/ce-ssru-navbar/page/borrow-app.html`)** ร่วมกับ **jsDelivr (`https://`)** เพื่อเลี่ยงข้อจำกัดที่ Froala ตัดแท็ก `<script>` ออกจากหน้า CMS (`borrow_updated_20261121.txt` ใช้ `<iframe>` ฝังแบบปลอดภัย) ประกอบด้วย 3 โหมด (**ทำรายการยืม**, **ส่งคืนและตรวจรับ**, และ **ระเบียบและขั้นตอน**) ค้นหา/กรองคลังอุปกรณ์เซนเซอร์ 23 รายการ + เพิ่มอุปกรณ์นอกรายการ, บันทึกร่างอัตโนมัติ, นำเข้าไฟล์ `.json` ตอนยืมเพื่อทำรายการคืนได้ทันที และดาวน์โหลดเอกสารออกมาเป็นไฟล์ **PDF (`.pdf`), Word (`.doc`), Excel (`.xlsx`), CSV (`.csv`), JSON (`.json`)** ได้โดยตรงไม่ต้องกด `Ctrl+P`
```html
<!-- สำหรับวางใน Froala CMS Code View (borrow_updated_20261121.txt) -->
<iframe src="https://kchayta32.github.io/ce-ssru-navbar/page/borrow-app.html" width="100%" height="1060" frameborder="0" style="width:100%; height:1060px; border:0; border-radius:12px; display:block; background:#ffffff;"></iframe>

<!-- ไฟล์ Asset ที่โหลดผ่าน jsDelivr ภายใน borrow-app.html -->
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.7/page/ce-borrow.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.7/page/ce-borrow.js"></script>
```

### 10. แบนเนอร์หน้าแรก: ระบบยืม–คืนอุปกรณ์ IoT (`banner_borrow_2066x761.png`)
แบนเนอร์ขนาด `2066 × 761 px` (`72 DPI`) สำหรับสไลด์หน้าแรก (`home_updated_20261121.txt`) เชื่อมต่อไปยังหน้า `/page/borrow` วางต่อท้ายสไลด์ `สถานที่ฝึกประสบการณ์วิชาชีพ (39 องค์กรพันธมิตร)`
```html
<img src="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.6/banner_borrow_2066x761.png" alt="ระบบยืม–คืนอุปกรณ์ IoT">
```

### 11. หน้าวารสารวิชาการ (`page/ce-journal.css`)
รองรับทั้งเวอร์ชันภาษาไทย (`.ce-journal-wrap`) และเวอร์ชันภาษาอังกฤษ (`.ce-journal-wrap.ce-journal-en`) สำหรับบทความวารสารวิชาการ รหัส 56–66 พร้อม UI motion (`ceJournalCardIn`, `<details>::details-content` smooth transition, left accent bar, rotating chevron badge, underline ink-draw) และเชื่อมต่อผ่าน `https://`
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.8/page/ce-journal.css" rel="stylesheet">
```

### 12. หน้าวารสารวิชาการระดับนานาชาติ (`page/ce-journal-international.css`)
รองรับทั้งเวอร์ชันภาษาไทย (`.ce-intlj-wrap`) และเวอร์ชันภาษาอังกฤษ (`.ce-intlj-wrap.ce-intlj-en`) จัดรูปแบบข้อมูลผู้แต่ง สังกัด และรายละเอียดการตีพิมพ์/ผู้ทรงคุณวุฒิ พร้อม UI motion และเชื่อมต่อผ่าน `https://`
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.8/page/ce-journal-international.css" rel="stylesheet">
```

### 13. หน้าเอกสารการจดสิทธิบัตรและอนุสิทธิบัตร (`page/ce-patent.css`)
รองรับทั้งเวอร์ชันภาษาไทย (`.ce-patent-wrap`) และเวอร์ชันภาษาอังกฤษ (`.ce-patent-wrap.ce-patent-en`) สำหรับรายการรหัส 58–62 พร้อมปุ่มเอกสารอนุสิทธิบัตร/สิทธิบัตรการออกแบบผลิตภัณฑ์ (`.ce-patent-doc-btn`) ที่มี hover motion, UI motion ของ `<details>` accordion และเชื่อมต่อผ่าน `https://`
```html
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.1.8/page/ce-patent.css" rel="stylesheet">
```

### 14. หน้าผลงานนักศึกษาแยกตามรายปี (`student-works/index.html`, `student-works/ce-student-works.css`, `student-works/ce-student-works.js`)
รวบรวมผลงานนักศึกษา รางวัล งานประชุมวิชาการระดับชาติ/นานาชาติ อนุสิทธิบัตร และโครงการแลกเปลี่ยนต่างประเทศแยกเป็นรายปี (พ.ศ. 2562–2569) จาก `http://www.ce.fit.ssru.ac.th/home` และเพจ Facebook `ComputerEngineeringSSRU` พร้อม **Expanding-Card Hero Carousel Motion** (การ์ดฝั่งขวาขยายเต็มจอเป็นพื้นหลังต่อเนื่อง + แถบความคืบหน้าอัตโนมัติ + เลือกกรองรายปี) และ **คลังผลงานรายปี + Modal รายละเอียด** โหลด CSS/JS/รูปภาพผ่าน jsDelivr (`https://`) และฝังใน CMS Froala ด้วย `<iframe>` (`student-works/froala_student_works.txt`)
```html
<!-- สำหรับวางใน Froala CMS Code View (student-works/froala_student_works.txt) -->
<iframe src="https://kchayta32.github.io/ce-ssru-navbar/student-works/" width="100%" height="920" frameborder="0" style="width:100%; height:920px; border:0; border-radius:14px; display:block; background:#090d16;"></iframe>

<!-- ไฟล์ Asset ที่โหลดผ่าน jsDelivr ภายใน student-works/index.html -->
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.2.0/student-works/ce-student-works.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.2.0/student-works/ce-student-works.js"></script>
```

### 15. หน้าคลังแฮชแท็กและโพสต์ตามแฮชแท็ก (`page/ce-hashtag.css`, `page/hashtag_updated_20261128.txt`, `page/hashtag_en_updated_20261128.txt`)
รองรับทั้งเวอร์ชันภาษาไทย (`.ce-ht-wrap`) และภาษาอังกฤษ (`.ce-ht-wrap.ce-ht-en`) สร้างด้วย **Pure CSS (`:has(#tag-...:target)` + `<details>`) โดยไม่ใช้ `<script>`** ปลอดภัยต่อ Froala CMS และ `<base href="...">` โหลด CSS/รูปภาพทั้งหมดจาก GitHub + jsDelivr ผ่าน `https://` เมื่อผู้ใช้คลิกแฮชแท็กจากหน้าข่าวสาร (`news/`) หรือผลงานนักศึกษา (`student-works/`) จะเข้าสู่ `/page/hashtag#tag-...` และกรองแสดงเฉพาะโพสต์ที่ติดแฮชแท็กนั้นทันที
```html
<!-- โหลด Stylesheet ผ่าน jsDelivr (https://) -->
<link href="https://cdn.jsdelivr.net/gh/kchayta32/ce-ssru-navbar@v1.2.5/page/ce-hashtag.css" rel="stylesheet">

<!-- ตัวอย่างลิงก์แฮชแท็กจากหน้าข่าวสาร -->
<a class="ce-tag-link" href="https://www.ce.fit.ssru.ac.th/page/hashtag#tag-ssru">#SSRU</a>
```
