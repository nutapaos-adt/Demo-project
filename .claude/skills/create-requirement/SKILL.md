---
name: create-requirement
description: "แปลง requirement ดิบจาก user ให้เป็นเอกสาร requirement อย่างเป็นทางการใน docs/01-requirements/01-spec, อัปเดต docs/01-requirements/backlog.md และบันทึก log ที่ docs/05-log ใช้เมื่อ user ให้ feature idea, business rule หรือ requirement ใหม่สำหรับโปรเจกต์ my-coffee-store หรือเรียกด้วย /create-requirement โดยตรง"
---

Skill นี้เป็นจุดเริ่มต้น (entry point) สำหรับแปลง requirement ดิบของ user ให้เป็นเอกสารในโปรเจกต์ my-coffee-store งานจริงทั้งหมด (การตั้งชื่อไฟล์, การถามคำถามเมื่อไม่แน่ใจ, การวิเคราะห์เอกสารเดิม, การอัปเดต backlog และ log) ถูกกำหนดไว้ใน subagent `requirement-writer` แล้ว — ห้ามเขียนกฎเหล่านั้นซ้ำที่นี่ ให้ทำตามขั้นตอนนี้แทน:

1. **รวบรวม requirement ดิบ**: ถ้า user พิมพ์ requirement มาพร้อมกับคำสั่งเรียก skill นี้แล้ว (หรือมีอยู่ใน `args`) ให้ใช้ข้อความนั้นได้เลย ถ้ายังไม่มี หรือดูสั้น/กำกวมเกินไปจนไม่พอสรุปเป็นเอกสารได้ ให้ถาม user ตรง ๆ ในแชท (ไม่ต้องใช้ tool พิเศษ) ว่าต้องการเพิ่ม requirement อะไร ให้เล่ารายละเอียดมาให้ครบที่สุดเท่าที่จะทำได้

2. **ส่งต่อให้ subagent**: เรียก tool `Agent` โดยระบุ `subagent_type: "requirement-writer"` และ `run_in_background: false` (ต้องรันแบบ foreground เพราะ subagent อาจต้องถามคำถามกลับ user แบบ interactive ระหว่างทำงาน) พร้อมส่ง context ให้ครบในตัว prompt:
   - ข้อความ requirement ดิบทั้งหมดที่ user ให้มา (quote ตรง ๆ ไม่สรุปเอง)
   - บริบทอื่นที่เกี่ยวข้องจากบทสนทนา เช่น ถ้า user อ้างอิงเอกสาร/ฟีเจอร์เดิมที่เคยคุยกันไว้ ให้บอก subagent ด้วยว่าอ้างถึงอะไร

3. **รายงานผลกลับ user**: เมื่อ subagent ทำงานเสร็จ ให้สรุปให้ user ทราบแบบสั้น ๆ ว่า:
   - สร้างเอกสารใหม่หรือแก้ไขเอกสารเดิม ที่ path ไหน (ใส่เป็น markdown link)
   - อัปเดต backlog.md และ log แล้ว
   - มี open question ที่ user ยังไม่ได้ตอบหรือไม่ (ถ้ามี ให้เน้นย้ำ)

ห้ามลงมือสร้าง/แก้ไขไฟล์ requirement เองโดยตรงใน skill นี้ ให้มอบหมายงานนั้นให้ subagent `requirement-writer` เสมอ เพื่อให้กฎการทำงานอยู่ที่จุดเดียว (single source of truth)
