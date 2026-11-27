# 🚚 Shipping Experience Analytics

**วิเคราะห์ผลกระทบของการส่งช้าและค่าส่งต่อความพึงพอใจของลูกค้า พร้อมจำลอง A/B test เปรียบเทียบ 2 แนวทางแก้ปัญหา**

โปรเจกต์ portfolio ของ Data Analyst ที่จำลองการทำงานจริงตั้งแต่รับโจทย์ที่ไม่ชัดเจน ไปจนถึงข้อเสนอแนะและคำถามต่อเนื่องจาก stakeholder

📄 **อ่านสรุปสำหรับผู้บริหาร (1 หน้า):** [`04_executive_summary.md`](./04_executive_summary.md)

---

## 📊 Dashboard

สร้างด้วย Power BI Desktop (ไม่มีลิงก์สาธารณะ) ดูได้จากภาพหน้าจอ PDF หรือดาวน์โหลดไฟล์ `.pbix` ไปเปิดเอง

<!-- เพิ่มไฟล์และภาพเหล่านี้หลังตกแต่ง dashboard เสร็จ -->

| หน้า | ตอบคำถาม | ภาพ |
|---|---|---|
| Overview | ปัญหาอยู่ที่ช่วงเวลาไหน | ![Overview](./03_dashboard/screenshots/01_overview.png) |
| Where | ปัญหากระจุกที่พื้นที่ใด | ![Where](./03_dashboard/screenshots/02_where.png) |
| Drivers | ส่งช้าหรือค่าส่ง อะไรเกี่ยวกับรีวิวต่ำ | ![Drivers](./03_dashboard/screenshots/03_drivers.png) |

ดาวน์โหลด: [`.pbix`](./03_dashboard/shipping_experience.pbix) (ข้อมูลฝังในไฟล์ เปิดได้โดยไม่ต้องต่อ BigQuery) · [PDF](./03_dashboard/shipping_experience.pdf)

---

## 📌 โจทย์ทางธุรกิจ

> *"เราได้ยิน complaint จากลูกค้าเรื่องการจัดส่งเยอะขึ้นในช่วงหลัง ช่วยดูหน่อยว่าเกิดอะไรขึ้น แล้วเราควรทำอะไรบ้าง"*
> VP of Operations (สถานการณ์จำลอง)

โจทย์กำกวมโดยตั้งใจ จึงเริ่มด้วยการตั้งคำถามเพื่อกำหนดขอบเขตก่อนวิเคราะห์ ดู [`00_stakeholder_request.md`](./00_stakeholder_request.md) และ [`01_clarifying_questions.md`](./01_clarifying_questions.md)

---

## 🔍 ข้อค้นพบสำคัญ

ข้อมูล: ออเดอร์ที่ส่งสำเร็จ 95,122 รายการ นิยาม "ไม่พอใจ" คือรีวิว 1-2 ดาว

1. **ส่งช้าคือตัวขับรีวิวต่ำที่แรงที่สุดที่วัดได้:** รีวิว 1-2 ดาวราว 9% (ส่งตรงเวลา), 49% (ช้า 1-7 วัน), 79% (ช้า 8 วันขึ้นไป) หลังควบคุม state, ค่าส่ง และจำนวนชิ้น odds ratio อยู่ที่ 10.2 และ 38.9
2. **ค่าส่งไม่พบผลที่วัดได้:** odds ratio 0.998 (ช่วงเชื่อมั่น 0.990 ถึง 1.007) สมมติฐานตั้งต้น "ส่งช้าและค่าส่งแพงซ้ำเติมกัน" **ไม่ถูกยืนยัน** (บันทึกเป็น dead end ใน [`02_analysis/`](./02_analysis/))
3. **ปัญหากระจุกตัว:** พ.ย. 2017, ก.พ. และ มี.ค. 2018 คิดเป็นราว 22% ของออเดอร์ แต่ราวครึ่งหนึ่งของออเดอร์ที่ส่งช้า ทุก state แย่ลงพร้อมกัน RJ หนักสุดและมีช่วงช้าเฉพาะตัว (ต.ค. 2017 ถึง มี.ค. 2018) แล้วกลับเป็นปกติตั้งแต่ เม.ย. 2018
4. **ออเดอร์หลายผู้ขายรีวิวแย่แม้ส่งตรงเวลา:** 46.6% เทียบกับ 21.0% (หลายชิ้น ผู้ขายรายเดียว) และ 7.5% (1 ชิ้น) ยังเป็น 4.7 เท่า (odds ratio) หลังควบคุมตัวแปรอื่น ยังไม่ทราบสาเหตุ
5. **A/B test จำลอง:** วัดทุกออเดอร์ใน state เสี่ยงแล้ว power ต่ำ (แจ้งเตือน 25%, ขยายวันประมาณการ 11%) แต่ถ้าวัดเฉพาะออเดอร์ที่ส่งช้า การแจ้งเตือนมี power 92% ด้วยตัวอย่างชุดเดิม **ผลของทางแก้ในส่วนนี้เป็นสมมติฐาน ไม่ใช่ผลจากข้อมูลจริง**

ข้อสังเกตสำคัญ: แม้แก้การส่งช้าได้ รีวิวแย่ราว 2 ใน 3 ทั้งระบบยังเหลืออยู่ (มาจากสาเหตุที่ dataset นี้อธิบายไม่ได้)

---

## 🧭 วิธีการวิเคราะห์

**เตรียมข้อมูล:** รวมข้อมูลเป็นระดับ order (ลบแถวซ้ำที่เกิดจากการจ่ายเงินหลายงวด, เลือกรีวิวล่าสุดต่อ order, เฉพาะสถานะ delivered) ตรวจแล้วว่าจำนวนแถวเท่ากับจำนวน order ที่ไม่ซ้ำ และ join รีวิวได้ 99.3%

| ส่วน | งานที่ทำ | ผลลัพธ์ |
|---|---|---|
| **Part 1** Business Health Dashboard | KPI ภาพรวม รายเดือน แยกตาม state | ระบุช่วงเวลาและพื้นที่ที่ผิดปกติ |
| **Part 2** Deep-Dive | chi-square, Cramér's V, logistic regression (ควบคุม state, ค่าส่ง, จำนวนชิ้น, ผู้ขาย), เจาะรายเดือนและ RJ | ข้อค้นพบ 1-4 ด้านบน |
| **Part 3** A/B Test จำลอง | สุ่มออเดอร์ 3 กลุ่ม, two-proportion z-test (Bonferroni), MDE, Monte Carlo power, A/A test, sensitivity, ต้นทุนต่อรีวิวแย่ที่ป้องกันได้ | ข้อค้นพบ 5 และข้อเสนอแนะ |

> ⚠️ **ส่วน A/B test เป็นการจำลอง:** dataset นี้ไม่มีการทดลองจริง ใช้ออเดอร์จริงและผลรีวิวจริงเป็นฐาน แล้วปรับผลตามสมมติฐานที่ระบุไว้ชัดเจนใน notebook ต้นทุนเป็นตัวเลขสมมติ ข้อสรุปจึงอยู่ในรูป "ถ้าผลจริงเป็นระดับนี้ จะได้อย่างนี้"

หลังนำเสนอมีคำถามต่อเนื่องจาก stakeholder (free shipping, ขนาดการทดลอง, RJ) ดู [`05_followup_iteration.md`](./05_followup_iteration.md)

---

## 🛠️ Tech Stack

| หมวด | เครื่องมือ |
|---|---|
| Data warehouse และ SQL | Google BigQuery (Standard SQL, window functions, CTE) |
| วิเคราะห์และสถิติ | Python: pandas, NumPy, SciPy, statsmodels (ใน Google Colab) |
| Visualization | Power BI Desktop (DAX) |
| Version control | Git / GitHub |

---

## 📊 ข้อมูลที่ใช้

[Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)

ใช้ตารางรวม (merged) จาก Kaggle ร่วมกับไฟล์รีวิวต้นฉบับ `olist_order_reviews_dataset.csv` <!-- ใส่ลิงก์ dataset ตารางรวมที่ใช้จริง -->

ไฟล์ข้อมูลไม่ได้อยู่ใน repo นี้ (ขนาดใหญ่ และเป็นข้อมูลของผู้อื่น) ดาวน์โหลดจาก Kaggle เอง

---

## 🚀 วิธีทำซ้ำ

1. **โหลด CSV เข้า BigQuery:** สร้าง dataset ชื่อ `olist` แล้วใช้ `bq load --autodetect --skip_leading_rows=1 --allow_quoted_newlines` (ถ้าชื่อคอลัมน์มีอักขระพิเศษ เช่น `/` ต้องเปลี่ยนเป็น `_` ก่อนโหลด) ตารางที่ต้องมี: `olist_merged` และ `olist_reviews`
2. **สร้างตารางวิเคราะห์:** รัน SQL ใน [`02_analysis/sql/`](./02_analysis/sql/) ตามลำดับโฟลเดอร์ (`01_build_order_level` ถึง `04_summary_tables`) ใน SQL ใช้ project ID ของผู้จัดทำ ให้แทนด้วยของคุณก่อนรัน
3. **รัน notebook ใน Google Colab:** [`part2_deep_dive.ipynb`](./02_analysis/part2_deep_dive.ipynb) แล้ว [`part3_ab_simulation.ipynb`](./02_analysis/part3_ab_simulation.ipynb) แก้ค่า `PROJECT` ในเซลล์แรกให้เป็น project ของคุณ
4. **ดู dashboard:** เปิดไฟล์ `.pbix` ด้วย Power BI Desktop

---

## 📁 โครงสร้างโปรเจกต์

```
├── 00_stakeholder_request.md      # โจทย์เริ่มต้น (จำลอง)
├── 01_clarifying_questions.md     # คำถามและการกำหนดขอบเขต
├── 02_analysis/
│   ├── sql/                       # SQL สร้างตารางวิเคราะห์ (แบ่งตามขั้นตอน)
│   ├── part2_deep_dive.ipynb      # Part 2: วิเคราะห์เชิงลึก
│   ├── part3_ab_simulation.ipynb  # Part 3: A/B test จำลอง
│   └── analysis_notes.md          # บันทึกผล ข้อจำกัด และ dead ends
├── 03_dashboard/                  # Power BI (.pbix), PDF, ภาพหน้าจอ
├── 04_executive_summary.md        # สรุปสำหรับผู้บริหาร 1 หน้า
├── 05_followup_iteration.md       # คำถามต่อเนื่องจาก stakeholder
└── README.md
```

---

## ⚠️ ข้อจำกัด

- ผลทั้งหมดเป็นความสัมพันธ์ ไม่ใช่การพิสูจน์เหตุและผล
- รวมเฉพาะออเดอร์ที่ส่งสำเร็จ ปัญหาจริงอาจหนักกว่านี้ และ review score เป็นตัวแทนของ complaint
- ข้อมูลไม่มีผู้ขนส่ง, support ticket หรือคุณภาพสินค้า จึงอธิบายรีวิวต่ำส่วนที่ไม่เกี่ยวกับการส่งช้าไม่ได้
- ช่วง "เดือนที่ส่งช้าพุ่ง" และ state เสี่ยงเลือกจากข้อมูลชุดเดียวกัน (in-sample)

รายละเอียดเพิ่มเติมใน [`02_analysis/analysis_notes.md`](./02_analysis/analysis_notes.md)

---

## 👤 ผู้จัดทำ

[ชื่อของคุณ] · [LinkedIn] · [Portfolio] · [Email]
