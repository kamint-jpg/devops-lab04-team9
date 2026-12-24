# Lab 05 คำตอบกลุ่ม (ทีม 9)

## Q0 ตารางบทบาท

| ลำดับ | ชื่อ-สกุล | username GitHub | บทบาทเพิ่มเติม | บทบาท Code Review (ส่วนที่ 2) | การ์ดส่วนที่ 1 | ผู้รีวิว PR |
|---|---|---|---|---|---|---|
| 1 | <ชื่อสมาชิก 1> | chalremponkao999-pixel | Maintainer | Maintainer | - | PR การ์ด Y (ส่วนที่ 1) |
| 2 | <ชื่อสมาชิก 2> | kamint-jpg | Scribe | Author | X | PR เตรียม README (ส่วนที่ 0) และ PR จาก fork (ส่วนที่ 3) |
| 3 | <ชื่อสมาชิก 3> | suphasink-creator | Issue keeper | Reviewer 1 | Y | PR cart.py (ส่วนที่ 2) |
| 4 | <ชื่อสมาชิก 4> | jaturaporn48 | Fork lead | Reviewer 2 | - | PR การ์ด X (ส่วนที่ 1) และ PR cart.py (ส่วนที่ 2) |

## Q0.1 Issue ปิดเองหลัง merge หรือไม่ และประโยชน์ของ Closes #n
* **ผลลัพธ์:** Issue ปิดเองอัตโนมัติหลัง merge (ยกเว้น PR #19 ที่ลืมแทน `<เลข Issue>` เป็นตัวเลขจริง จึงต้องปิดเองหรือแก้คำอธิบายให้ถูกต้อง)
* **ประโยชน์:** เมื่อย้อนดูประวัติในอีก 3 เดือน จะช่วยให้ทีมสามารถสืบค้นกลับไปได้ว่าโค้ดหรือการเปลี่ยนแปลงใน PR นั้นๆ เกิดขึ้นจากความต้องการ (Requirement) หรือบั๊กใดใน Issue โดยไม่ต้องไปไล่ถามคนที่ทำ ทำให้เห็นบริบทของงานครบถ้วน

## Q1.1 ตาราง Conflict บนเว็บ และสาเหตุ/วิธีป้องกัน

| รอบ | ผู้ถือการ์ด X / Y | PR ที่เกิด conflict (#) | แก้ที่ไหน | ข้อความสุดท้ายที่ตกลงใช้ และเหตุผล |
|---|---|---|---|---|
| 1 ชื่อทีม | X: kamint-jpg / Y: suphasink-creator | #<เลข PR การ์ด Y> | เว็บ | <ใส่ชื่อทีมที่ตกลงกัน> (เหตุผล: <เช่น เป็นชื่อที่สมาชิกทุกคนชอบและสื่อถึงทีม>) |

* **ทำไมจึงเกิด conflict ทั้งที่ทำคนละ branch:** เพราะทั้งการ์ด X และการ์ด Y แตก branch ออกจาก `main` เดียวกัน และแก้ไข **บรรทัดเดียวกัน** ในไฟล์ `README.md` เมื่อ X merge เข้า `main` ไปก่อน ทำให้ฐานข้อมูลบน `main` เปลี่ยนไป Git จึงไม่รู้ว่าจะเลือกข้อความของใครใน PR ของ Y
* **วิธีป้องกัน:** สื่อสารแบ่งขอบเขตงานกันให้ชัดเจนก่อนเริ่มทำ (หลีกเลี่ยงการแก้ไฟล์และบรรทัดเดียวกันพร้อมกัน) และหมั่นสั่ง `git pull` เพื่ออัปเดต branch ให้ทัน `main` ล่าสุดอยู่เสมอ

## Q1.2 ความเหมาะสมของการแก้ conflict ในเครื่อง vs บนเว็บ
* เมื่อ conflict เกิดขึ้นในโค้ดที่ต้องรันเทสต์ก่อน push **ควรแก้ conflict ในเครื่อง (Local)** 
* **เหตุผล:** เพราะการแก้บนเว็บเป็นการแก้แค่ข้อความ (Text) ไม่สามารถรัน Unit Test, ตรวจสอบ Syntax หรือ Compile โค้ดได้ ทำให้เสี่ยงต่อการเกิดบั๊กหรือโค้ดพังเมื่อ merge เข้า `main`

## Q2.1 บันทึกการรีวิว PR #19 (cart.py)

ลิงก์ PR: https://github.com/kamint-jpg/devops-lab04-team9/pull/19

| # | ไฟล์/บรรทัด | ปัญหาที่พบ | พบโดย | comment ที่เขียนใน PR |
|---|---|---|---|---|
| 1 | cart.py:1 | `import os, sys` มี module ที่ไม่ได้ใช้งาน | Reviewer 2 / ผู้รีวิว | ควรลบ module ที่ไม่ได้ใช้ออกเพื่อให้โค้ดสะอาด |
| 2 | cart.py:3 | Hardcode `API_KEY` ไว้ในโค้ดโดยตรง | jaturaporn48 | ไม่ควร hardcode API_KEY ในโค้ด แนะนำให้เก็บใน `.env` และดึงผ่าน `os.environ.get("API_KEY")` |
| 3 | cart.py:6-7 | ชื่อฟังก์ชัน `f(c)` และตัวแปร `t`, `i` ไม่สื่อความหมาย | Reviewer 2 | ควรเปลี่ยนชื่อเป็น `calculate_total(cart)`, `total`, `item` เพื่อให้อ่านง่าย |
| 4 | cart.py:10 | มีโค้ดที่ comment ทิ้งไว้ (`# d = t * 0.1`) | suphasink-creator | ทำให้ไฟล์ดูรกและไม่ชัดเจน แนะนำให้ลบออก |
| 5 | cart.py:15 | `average_price` ไม่ดักกรณีตะกร้าว่าง (`len(c) == 0`), ราคาติดลบ หรือข้อมูลขาด | suphasink-creator | อาจเกิด `ZeroDivisionError` ควรเช็ก `if not cart: return 0` และตรวจสอบ `price`/`qty` |
| 6 | PR Title/Desc | ชื่อ PR และ commit message เป็น `"update"` ไม่สื่อความหมาย และไม่มีคำอธิบาย/วิธีทดสอบ | Reviewer 1 / 2 | ควรตั้งชื่อให้บอกสิ่งที่แก้ และเขียนวิธีทดสอบไว้ในคำอธิบาย PR |

* **จุดที่กลุ่มหาไม่พบจนกว่าจะรันโค้ดจริง:** ปัญหา `ZeroDivisionError` เมื่อส่งตะกร้าว่าง `[]` เข้ามา หรือ `KeyError` เมื่อข้อมูลสินค้าขาด `price`/`qty`

## Q2.2 หาก API_KEY เป็นของจริง การลบบรรทัดใน commit ใหม่เพียงพอหรือไม่
* **ไม่เพียงพอครับ** เพราะคีย์เดิมยังคงถูกบันทึกอยู่ใน **ประวัติของ Git (Git History)** ทำให้ใครก็ตามที่ clone repository ไปสามารถย้อนดู commit เก่าๆ เพื่อขโมยคีย์ได้
* **สิ่งที่ต้องทำเพิ่ม:** 
  1. **Revoke / Rotate Key** ทันที (ยกเลิกคีย์เก่าที่หลุดไป และสร้างคีย์ใหม่แทน)
  2. ล้างคีย์ออกจากประวัติ Git ด้วยเครื่องมือ เช่น `git filter-repo` หรือ BFG Repo-Cleaner (หากจำเป็น)

## Q2.3 วิธี merge ที่กลุ่มเลือก และผลต่อกราฟ Insights → Network
* **วิธีที่กลุ่มเลือก:** `<เช่น Create a merge commit หรือ Squash and merge>`
* **เหตุผล:** `<ถ้าเลือก Squash: รวมทุก commit ย่อยที่แก้ตามรีวิวเป็น commit เดียว ทำให้ประวัติบน main สะอาด อ่านง่าย / ถ้าเลือก Merge commit: เก็บประวัติการแก้ทุกขั้นตอนครบถ้วน>`
* **ผลต่อกราฟ Network:** `<Squash/Rebase จะทำให้กราฟเป็นเส้นตรง ไม่มีเส้นโค้งแยก-รวมที่ซับซ้อน / Merge commit จะมีเส้นกิ่งแตกออกไปและวนกลับมารวมเป็นวงกลม>`

## Q3.1 ตาราง Fork ข้ามกลุ่ม และความต่างของ origin กับ upstream

| รายการ | repo ของเรา (เจ้าของ) | repo ที่เราไปช่วย (contributor) |
|---|---|---|
| จุดผิดที่ใส่ไว้ / กลุ่มและลิงก์ fork | <คำผิดที่ใส่ใน README> | <กลุ่มคู่ และลิงก์ fork ของเรา> |
| Issue # / branch บน fork | #<เลข Issue ของเรา> | fix/readme-typo |
| PR จากกลุ่มที่ / # | กลุ่ม <เลขกลุ่มคู่> / #<เลข PR> | #<เลข PR ที่ส่งไป upstream> |

* **`origin`** ชี้ไปที่ **Fork repository ในบัญชีของเราเอง** ใช้สำหรับ push งานและดึงโค้ดที่เราแก้ไข
* **`upstream`** ชี้ไปที่ **Repository ต้นฉบับของกลุ่มคู่** ใช้สำหรับดึงอัปเดตล่าสุด (`git fetch upstream` / `git pull upstream main`) มาซิงก์ให้ fork ของเราทันสมัย

## Q3.2 ทำไม Approve ของผู้ร่วมพัฒนาจาก fork จึงไม่ทำให้ PR ผ่าน Ruleset
* เพราะ Ruleset ของ GitHub กำหนดว่าผู้ที่จะ Approve PR ได้ต้องมีสิทธิ์เขียน (Write access / Collaborator) ใน repository นั้นๆ เพื่อความปลอดภัย ป้องกันคนนอกมากด Approve โค้ดอันตรายเข้าสู่ branch หลัก (`main`) ของโปรเจกต์

## Q4.1 Branching Strategy สำหรับโครงงานกลุ่ม
* **โครงงานกลุ่มจะใช้:** **GitHub Flow**
* **เหตุผล:** ทีมมีขนาดเล็ก (3-4 คน) เน้นความคล่องตัวและส่งงานต่อเนื่อง ไม่ซับซ้อนเหมือน Git Flow ทำให้สามารถแตก feature branch จาก `main` เปิด PR รีวิว แล้ว merge เพื่อ deploy ได้ทันที
* **ตัวอย่างชื่อ branch 2 ชื่อ:**
  1. `feature/21-login-page`
  2. `fix/22-cart-calculation-bug`

## Q4.2 ผลคำสั่ง `git log --oneline --graph -15`
```text
$ git log --oneline --graph -15
*   68e63f7 (HEAD -> docs/answers, origin/main, origin/HEAD, main) Merge pull request #23 from thanakritb-byte/fix/readme-typo
|\
| * cf87ab6 docs: แก้คำ ผิดในหวัข้อวิธีทำ งานของทีม
|/
*   604b213 Merge pull request #21 from kamint-jpg/docs/typo-for-lab
|\
| * dbea6c7 docs: ใส่คำผิดสำหรับแล็บ fork
* |   2c7b937 Merge pull request #20 from kamint-jpg/docs/reflection-367402360074
|\ \
| * | 8e95799 docs: add reflection for 367402360074
* | |   7b57718 Merge pull request #19 from kamint-jpg/feature/cart-total
|\ \ \
| |_|/
|/| |
| * | d6f2e88 (origin/feature/cart-total, feature/cart-total) fix: แก้ไขโค้ดตามผลการรีวิวและเพิ่มการตรวจสอบข้อมูล
| * | 009c15d update
|/ /
* |   487e8ba Merge pull request #17 from kamint-jpg/feature/team-name-y
|\ \
| * | 92f19df docs:Suphasin (การ์ด Y)
|/ /
* |   63d6e4f Merge pull request #16 from kamint-jpg/feature/team-name-x
|\ \
| * | 67e4d01 (origin/feature/team-name-x, feature/team-name-x) docs:Kaminx (การ์ด X)
:
*   68e63f7 (HEAD -> docs/answers, origin/main, origin/HEAD, main) Merge pull request #23 from thanakritb-byte/fix/readme-typo
|\
| * cf87ab6 docs: แก้คำ ผิดในหวัข้อวิธีทำ งานของทีม
|/
*   604b213 Merge pull request #21 from kamint-jpg/docs/typo-for-lab
|\
| * dbea6c7 docs: ใส่คำผิดสำหรับแล็บ fork
* |   2c7b937 Merge pull request #20 from kamint-jpg/docs/reflection-367402360074
|\ \
| * | 8e95799 docs: add reflection for 367402360074
* | |   7b57718 Merge pull request #19 from kamint-jpg/feature/cart-total
|\ \ \
| |_|/
|/| |
| * | d6f2e88 (origin/feature/cart-total, feature/cart-total) fix: แก้ไขโค้ดตามผลการรีวิวและเพิ่มการตรวจสอบข้อมูล
| * | 009c15d update
|/ /
* |   487e8ba Merge pull request #17 from kamint-jpg/feature/team-name-y
|\ \
| * | 92f19df docs:Suphasin (การ์ด Y)
|/ /
* |   63d6e4f Merge pull request #16 from kamint-jpg/feature/team-name-x
|\ \
| * | 67e4d01 (origin/feature/team-name-x, feature/team-name-x) docs:Kaminx (การ์ด X)
:
