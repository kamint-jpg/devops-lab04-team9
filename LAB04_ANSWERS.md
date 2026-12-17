# Lab 04 คำตอบกลุ่ม (ทีม 9)

## Q0 ตารางบทบาท
นาย เฉลิมพล บัวเพชร Tester: รันเทสต์ทั้งหมดบน main หลังทุก merge
percent(part, whole) / feature/percent
นาย ศุภสิน ขุนแสง Reviewer lead: ดูแล checklist การ review maximum(numbers) / feature/maximum
นาย คามิน เทพสุวรรณ Maintainer: สร้าง repo, ตั้งRuleset, merge PR, ออก Release modulo(a, b) / feature/modulo
นาย จตุรพร อินทองช่วย ตำแหน่ง Scribe: รวบรวมคำตอบกลุ่มลง LAB04_ANSWERS.md average(numbers) / feature/average

## Q1.1 การเพิ่มเพื่อนเป็น Collaborator ต่างจากการให้เพื่อน Fork repository อย่างไร แบบใดเหมาะกับทีมภายในองค์กร

คำตอบ - Collaborator คือการเชิญสมาชิกเข้ามาทำงานใน Repository เดียวกัน โดยสามารถสร้าง Branch, Push โค้ด และเปิด Pull Request ได้ตามสิทธิ์ที่ได้รับ
คำตอบ คำตอบ - Collaborator คือการเชิญสมาชิกเข้ามาทำงานใน Repository เดียวกัน โดยสามารถสร้าง Branch, Push โค้ด และเปิด Pull Request ได้ตามสิทธิ์ที่ได้รับ
- Fork คือการคัดลอก Repository ไปเป็น Repository ของตนเอง ทำให้สามารถพัฒนาโค้ดแยกจาก Repository ต้นฉบับได้ และส่ง Pull Request กลับมายังต้นฉบับได้


## Q2.1 วางข้อความ error ที่ได้ และอธิบายว่าทำไมทีม DevOps จึงห้าม push ตรงเข้า main แม้ผู้ push จะเป็นเจ้าของ repository

คำตอบ remote: error: GH013: Repository rule violations found for refs/heads/main.
คำตอบ คำตอบ remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: Review all repository rules at https://github.com/kamint-jpg/devops-lab04-team9/rules?ref=refs%2Fheads%2Fmain
remote:
remote: - Changes must be made through a pull request.
remote:
To https://github.com/kamint-jpg/devops-lab04-team9.git
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/kamint-jpg/devops-lab04-team9.git'+

## Q3.1 Pull Request ต่างจากการสั่ง git merge ในเครื่องตัวเองอย่างไร ระบุสิ่งที่ PR ให้ทีมแต่ git merge ไม่ให้ อย่างน้อย 2 ข้อ
คำตอบ ull Request (PR) เป็นการขอรวมโค้ดจาก Branch หนึ่งเข้าสู่ Branch หลัก โดยเปิดให้สมาชิกในทีมตรวจสอบและแสดงความคิดเห็นก่อนนำโค้ดไปรวมกัน ส่วน git merge เป็นคำสั่งสำหรับรวม Branch เข้าด้วยกันโดยตรง


## Q3.1 Pull Request ต่างจากการสั่ง git merge ในเครื่องตัวเองอย่างไร ระบุสิ่งที่ PR ให้ทีมแต่ git merge ไม่ให้ อย่างน้อย 2 ข้อ
คำตอบ Pull Request (PR) เป็นการขอรวมโค้ดจาก Branch หนึ่งเข้าสู่ Branch หลัก โดยเปิดให้สมาชิกในทีมตรวจสอบและแสดงความคิดเห็นก่อนนำโค้ดไปรวมกัน ส่วน git merge เป็นคำสั่งสำหรับรวม Branch เข้าด้วยกันโดยตรง

สิ่งที่ Pull Request ให้ทีม แต่ git merge ไม่ให้ ได้แก่
1. Code Review สมาชิกสามารถตรวจสอบโค้ด แสดงความคิดเห็น และเสนอให้แก้ไขก่อน Merge ได้
2. การอนุมัติก่อนรวมโค้ด สามารถกำหนดให้ต้องมีผู้ Approve อย่างน้อย 1 คน
3. การติดตามประวัติ สามารถดูผู้สร้าง PR ผู้ตรวจสอบ และรายละเอียดการเปลี่ยนแปลงได้
4. การเชื่อมต่อ CI/CD สามารถตรวจสอบและทดสอบโค้ดอัตโนมัติก่อน Merge ได้
ดังนั้น Pull Request จึงเหมาะกับการทำงานเป็นทีมมากกว่า เพราะช่วยควบคุมคุณภาพและลดข้อผิดพลาดก่อนนำโค้ดเข้าสู่ Branch หลัก

## Q4.1 คัดลอก comment ที่กลุ่มเขียนใน review มา 2 ตัวอย่าง และบอกว่าผู้เขียนแก้อะไรตาม comment นั้น
คำตอบ ยังไม่มีเทสต์กรณี list ว่าง ช่วยเพิ่ม assertRaises(ValueError)

## Q4.2 ผู้เขียน PR กด Approve PR ของตัวเองได้หรือไม่ ทำไม GitHub จึงออกแบบแบบนั้น
คำตอบ ควรเพิ่มการทดสอบกรณีหารด้วยศูนย์ เพื่อป้องกันข้อผิดพลาดเมื่อผู้ใช้ส่งค่าเป็น 0
ไม่ได้ เพราะ GitHub ไม่อนุญาตให้ผู้สร้าง Pull Request อนุมัติ PR ของตนเอง เพื่อให้มีบุคคลอื่นตรวจสอบโค้ดอย่างเป็นอิสระ ช่วยลดความผิดพลาดจากการตรวจสอบงานของตนเอง และเพิ่มความน่าเชื่อถือในการทำงานร่วมกันเป็นทีม

## Q5.1 ทำไมจึงเกิด conflict ทั้งที่แต่ละคนเขียนฟังก์ชันคนละตัว ระบุบรรทัดที่ชนกัน
คำตอบ เกิด Merge Conflict เพราะสมาชิกหลายคนแก้ไขไฟล์เดียวกันในตำแหน่งใกล้เคียงกันหรือบรรทัดเดียวกัน แม้ว่าจะเขียนฟังก์ชันคนละตัวก็ตาม
บรรทัดที่ชนกัน ได้แก่
1. บรรทัด import ในไฟล์ test_calculator.py เพราะสมาชิกแต่ละคนเพิ่มชื่อฟังก์ชันของตนเองเข้าไปในบรรทัดเดียวกัน
2. บริเวณท้ายไฟล์ calculator.py เพราะสมาชิกเพิ่มฟังก์ชันต่อท้ายไฟล์ในตำแหน่งเดียวกัน

## Q5.2 ถ้าผู้แก้ conflict เลือกเก็บแค่โค้ดของตนเองแล้ว push ทีมจะรู้ได้อย่างไร และในสัปดาห์ที่ 5 CI จะช่วยจับปัญหานี้ได้อย่างไร
คำตอบ ทีมสามารถตรวจสอบได้จาก Code Review, GitHub Pull Request, Git Log และการทดสอบโปรแกรม หากพบว่าฟังก์ชันของสมาชิกคนอื่นหายไป สามารถตรวจสอบประวัติการแก้ไขและเปรียบเทียบโค้ดก่อน Merge ได้

ส่วน CI ในสัปดาห์ที่ 5 จะช่วยตรวจสอบโค้ดโดยอัตโนมัติเมื่อมีการเปิดหรืออัปเดต Pull Request เช่น
1. รัน Unit Test เพื่อตรวจสอบว่าฟังก์ชันทั้งหมดทำงานถูกต้องหรือไม่
2. ตรวจสอบว่ามี Test Case ใดไม่ผ่านหรือไม่
3. แจ้งผลการทดสอบบน Pull Request
4. ป้องกันไม่ให้ Merge โค้ดที่ไม่ผ่านการทดสอบ หากตั้งค่า Ruleset ให้ Require status checks to pass

## Q5.3เสนอวิธีทำงานที่ช่วยลด conflict อย่างน้อย 2 วิธี (เชื่อมกับ Trunk-based Development ในสไลด์)
คำตอบ 1. แบ่งหน้าที่และแยกไฟล์ในการพัฒนาให้ชัดเจน เพื่อลดโอกาสที่สมาชิกหลายคนจะแก้ไขไฟล์หรือบรรทัดเดียวกัน
2. Pull โค้ดล่าสุดจาก main ก่อนเริ่มพัฒนาทุกครั้ง เพื่อให้สมาชิกทำงานบนโค้ดเวอร์ชันล่าสุด
3. ใช้ Feature Branch ที่มีอายุสั้น และ Merge กลับเข้า main บ่อย ๆ ไม่ปล่อยให้ Branch แยกจาก main เป็นเวลานาน
4. สื่อสารกับสมาชิกในทีมก่อนแก้ไขไฟล์เดียวกัน เพื่อป้องกันการแก้ไขโค้ดซ้ำซ้อน

## Q6.1
คำตอบ

คำตอบ  1. แบ่งหน้าที่และแยกไฟล์ในการพัฒนาให้ชัดเจน เพื่อลดโอกาสที่สมาชิกหลายคนจะแก้ไขไฟล์หรือบรรทัดเดียวกัน
2. Pull โค้ดล่าสุดจาก main ก่อนเริ่มพัฒนาทุกครั้ง เพื่อให้สมาชิกทำงานบนโค้ดเวอร์ชันล่าสุด
3. ใช้ Feature Branch ที่มีอายุสั้น และ Merge กลับเข้า main บ่อย ๆ ไม่ปล่อยให้ Branch แยกจาก main เป็นเวลานาน
4. สื่อสารกับสมาชิกในทีมก่อนแก้ไขไฟล์เดียวกัน เพื่อป้องกันการแก้ไขโค้ดซ้ำซ้อ

## Q6.1
คำตอบ 
* 7cb4024 (HEAD -> feature/average, origin/feature/average) docs: add lab04 answers
*   26bb077 fix: resolve merge conflict
|\
| *   01fe15c (origin/main, origin/HEAD) Merge pull request #4 from kamint-jpg/feature/maximum
| |\
| | *   d45f42d (origin/feature/maximum) merge: แก้ conflict กับ main ใน feature/maximum
| | |\
| | |/
| |/|
| * |   f8c4d3b Merge pull request #3 from kamint-jpg/feature/modulo
| |\ \
| | * | aefc75c test: เพิ่มเทสต์ modulo กรณีหารด้วยศูนย์
| | * | d5be2a6 (origin/feature/modulo) feat: เพิ่มฟังก์ชัน modulo พร้อมเทสต์
| |/ /
| | * 205696a test: เพิ่มเทสต์ maximum กรณี list ว่าง


## Q6.2
คำตอบ ขั้นตอนที่ CI สามารถทำแทนคนได้ ได้แก่
1. รัน Unit Test เพื่อตรวจสอบการทำงานของฟังก์ชันต่าง ๆ
2. ตรวจสอบว่าโค้ดมีข้อผิดพลาดหรือไม่
3. ตรวจสอบว่า Test Case ผ่านหรือไม่ผ่าน
4. แจ้งผลการทดสอบอัตโนมัติบน Pull Request
5. ป้องกันการ Merge หากการทดสอบไม่ผ่านตามเงื่อนไข Ruleset
ขั้นตอนที่ยังต้องใช้คน Review ได้แก่
1. ตรวจสอบว่าโค้ดมีความถูกต้องและอ่านเข้าใจง่ายหรือไม่
2. ตรวจสอบว่าการเขียนโปรแกรมเหมาะสมและตรงตามความต้องการหรือไม่
3. แสดงความคิดเห็นและเสนอแนวทางแก้ไขโค้ด
4. พิจารณาว่าควร Approve หรือ Request changes
5. ตรวจสอบความเหมาะสมของการแก้ไข Conflict และการทำงานร่วมกันของสมาชิก
