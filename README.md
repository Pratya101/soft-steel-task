# SoftSteel บอร์ดงาน (สไตล์ Trello)

บอร์ดงานแบบ Trello: **บอร์ด → ลิสต์ → การ์ด**, ลากและวาง และเก็บข้อมูลด้วย **Supabase (Postgres + RLS)**.

## 1) ตั้งค่า Supabase

1. เปิด Supabase Dashboard → **Database** → **SQL Editor**
2. รันไฟล์: `supabase/schema.sql`
3. Supabase Dashboard → **Authentication**: เปิดใช้งาน **Email** provider (ถ้าต้องการให้สมัครแล้วเข้าได้ทันทีตอน dev ให้ปิด email confirmation ชั่วคราว)
4. Supabase Dashboard → **Authentication → URL Configuration**: เพิ่ม `https://soft-steel-task.vercel.app` ใน Additional Redirect URLs

## 2) ตั้งค่า env

สร้างไฟล์ `.env` (ดู `.env.example`):

```bash
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
VITE_AUTH_REDIRECT_URL=https://soft-steel-task.vercel.app
```

## 3) Run

```bash
npm install
npm run dev
```

## Notes

- โครงสร้างข้อมูล: `boards`, `lists`, `cards` (ดู `supabase/schema.sql`) และมี `boards.position` สำหรับจัดลำดับบอร์ดด้วยการลากวาง
- การ์ดรองรับอัปโหลดรูป (`cards.image_url`) ผ่านหน้าแก้ไขการ์ด
- RLS: ผู้ใช้ที่ login แล้วสามารถเห็น/แก้ไขบอร์ดร่วมกันได้ทั้งหมด (`owner_id` ยังเก็บผู้สร้างบอร์ด)
- Assign งาน: การ์ดมี `assignee_id` และมีตาราง `user_profiles` สำหรับ list ผู้ใช้ โดย sync จาก `auth.users` อัตโนมัติ (และ client จะ upsert `last_seen_at` ตอน login)
# soft-steel-task
