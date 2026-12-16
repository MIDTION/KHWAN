# KHWAN | ขวัญ

**The Forgotten Village** · Roblox · Singleplayer · First Person · Pre-production 0.2

คินกลับบ้านในวันเกิดปีที่ 20 พบเค้กที่แม่เตรียมไว้ รอยเลือด และจดหมายที่พาเขากลับไปยังหมู่บ้านซึ่งเขาจำไม่ได้ว่าเคยจากมา

## เริ่มอ่าน

- [แผนพัฒนาและงานถัดไป](ROADMAP.md) · [กฎสำหรับ Codex](AGENTS.md)
- [ภาพรวมเกม](docs/GDD.md) · [ระบบการเล่น](docs/GAMEPLAY.md)
- [เรื่องหลักและฉากจบ](docs/STORY.md) · [ตัวละคร](docs/CHARACTERS.md) · [โลกและอาคม](docs/WORLD_LORE.md)
- [บทนำ](docs/chapters/PROLOGUE.md) · [บ้านมาลีและบท 1](docs/chapters/CHAPTER_01.md) · [บท 2–8](docs/chapters/CHAPTER_02-08.md)

เอกสารมีสปอยล์ถึงตอนจบ ใช้ชื่อเล่นเท่านั้น

## เปิดโครงงานใน Roblox Studio

ตอนนี้มีเอกสารและโครง Rojo ยังไม่มีฉากหรือสคริปต์เกม เป้าหมายแรกคือทดสอบบ้านพักมาลี 5–10 นาที

1. ติดตั้ง Roblox Studio, Rojo CLI และปลั๊กอิน Rojo ที่เข้ากัน
2. จากราก repo รัน `rojo serve default.project.json`
3. เปิด Baseplate ใหม่ ตั้ง Max Players เป็น 1 เชื่อมผ่านปลั๊กอิน Rojo และตรวจรายการเปลี่ยนแปลงก่อน Sync
4. วางโค้ดกล้องและภาพหลอนใน `src/client` สถานะเรื่องและเซฟใน `src/server` ส่วนที่ใช้ร่วมกันใน `src/shared`

ไฟล์ [default.project.json](default.project.json) เชื่อมเฉพาะโฟลเดอร์โค้ด เก็บฉากและ Terrain แยกใน Studio สำรอง Place ก่อน sync เก็บต้นฉบับงานศิลป์ใน `assets/` และเครื่องมือ Blender ใน `tools/blender/`
