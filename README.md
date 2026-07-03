# KDS Trans Ops & Finance

Sistem operasional rental, piutang, armada, driver, perjalanan, maintenance, cashflow, dan profitabilitas KDS Trans. Seluruh UI berbahasa Indonesia, mobile-first, memakai zona waktu `Asia/Jakarta`, locale `id-ID`, dan mata uang Rupiah.

## Stack

- Next.js 16 App Router, React 19, TypeScript strict
- Tailwind CSS 4 dan komponen bergaya shadcn/ui
- Supabase PostgreSQL, Auth, Storage, RLS, dan SSR cookie session
- React Hook Form + Zod, TanStack Query, Recharts
- jsPDF untuk PDF dan SheetJS untuk Excel
- Vitest untuk unit test

## Menjalankan aplikasi

Prasyarat: Node.js 20 atau lebih baru, npm, Supabase CLI, dan Docker (untuk Supabase lokal).

```bash
npm install
cp .env.example .env.local
npm run dev
```

Buka `http://localhost:3000`. Tanpa environment Supabase, aplikasi masuk ke mode evaluasi UI dan tombol login akan membuka dashboard Owner demo. Mode tersebut tidak menyimpan transaksi. Untuk operasi end-to-end persisten, siapkan Supabase seperti bagian berikut.

## Environment variables

```env
NEXT_PUBLIC_SUPABASE_URL=https://PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxx
SUPABASE_SECRET_KEY=sb_secret_xxx
NEXT_PUBLIC_APP_URL=http://localhost:3000

# mock (development) atau production
WHATSAPP_MODE=mock
WHATSAPP_API_URL=
WHATSAPP_API_TOKEN=
WHATSAPP_SENDER_ID=
```

`SUPABASE_SECRET_KEY` hanya boleh dipakai pada server dan tidak boleh memiliki prefix `NEXT_PUBLIC_`. Aplikasi utama mengandalkan session user + RLS; secret key disediakan untuk job terjadwal/admin terkontrol, bukan akses browser.

## Setup Supabase

### Lokal

```bash
supabase init
supabase start
supabase db reset
```

`db reset` menjalankan migration di `supabase/migrations/` lalu `supabase/seed.sql`. Salin Project URL dan publishable key lokal ke `.env.local`.

### Project cloud

```bash
supabase login
supabase link --project-ref PROJECT_REF
supabase db push
```

Untuk data demo cloud, jalankan `supabase/seed.sql` sekali melalui SQL Editor. Jangan jalankan seed pada database produksi yang telah berisi transaksi.

### Seed user

Seluruh akun seed memakai password `KdsTrans2026!`:

| Role | Email |
|---|---|
| Owner | `owner@kdstrans.id` |
| Admin Rental | `admin@kdstrans.id` |
| Finance | `finance@kdstrans.id` |
| Operational Supervisor | `ops@kdstrans.id` |
| Driver 1 | `driver1@kdstrans.id` |
| Driver 2 | `driver2@kdstrans.id` |

Ganti seluruh password seed sebelum lingkungan dapat diakses publik.

## Membuat user dan role

1. Buat user di Supabase Authentication > Users.
2. Salin UUID user.
3. Masukkan profil dengan organisasi dan role yang benar:

```sql
insert into public.profiles (id, organization_id, full_name, role, phone)
values ('AUTH_USER_UUID', 'ORGANIZATION_UUID', 'Nama Pengguna', 'finance', '62812...');
```

Role valid: `owner`, `admin_rental`, `finance`, `operational_supervisor`, dan `driver`. Untuk role driver, hubungkan `drivers.profile_id` dengan UUID user. RLS memastikan driver hanya membaca/mengubah trip yang ditugaskan kepadanya.

## Arsitektur database

Migration utama berisi:

- Master: `organizations`, `profiles`, `role_permissions`, `customers`, `drivers`, `vehicles`, `vehicle_documents`.
- Rental: `bookings`, `booking_units`, `booking_line_items`, `invoices`, `payments`.
- Operasional: `trips`, `expenses`, `expense_categories`, `maintenance_records`, `maintenance_schedules`.
- Finansial: `financial_accounts`, `cash_transactions`.
- Sistem: `notifications`, `activity_logs`, `app_settings`, `file_attachments`.
- Views: `vw_booking_financial_summary`, `vw_receivables`, `vw_vehicle_profitability`, `vw_daily_cashflow`, `vw_dashboard_metrics`, `vw_maintenance_alerts`, `vw_vehicle_utilization`.

Nominal memakai `numeric(15,2)`, transaksi memakai UUID, dan transaksi yang pernah diproses tidak bisa dihapus permanen. Gunakan status batal/void sehingga audit trail dan konsistensi saldo tetap terjaga.

### Integritas penting

- Constraint PostgreSQL `EXCLUDE USING gist` menolak jadwal unit yang tumpang tindih. Interval memakai batas `[)` sehingga booking berikutnya boleh mulai tepat saat booking sebelumnya selesai.
- Booking tidak dapat menjadi `dikonfirmasi` tanpa pembayaran disetujui, kecuali override eksplisit.
- Hanya pembayaran `disetujui` yang membentuk cash-in.
- Hanya pengeluaran `dibayar` setelah approval yang membentuk cash-out.
- Refund memakai cash-out dan tidak dicampur sebagai pendapatan rental.
- Perubahan penting dicatat ke `activity_logs` oleh trigger database.
- Storage privat menggunakan folder pertama berupa `organization_id`; file dibaca lewat signed URL.

## Modul aplikasi

- Dashboard Owner: KPI, alert, cashflow, utilisasi, profit dan biaya armada.
- Booking: multi-unit, jadwal, status, line item, tagihan, invoice, timeline, dan template WhatsApp.
- Pembayaran/Piutang: verifikasi, sisa tagihan, aging, reminder, serta export.
- Armada: kondisi, tarif, dokumen, kilometer, servis, pendapatan, biaya, dan laba unit.
- Driver/Perjalanan: penugasan, odometer, foto kondisi, biaya trip, dan portal mobile.
- Pengeluaran/Approval: pengajuan, persetujuan, pembayaran, void, dan bukti transaksi.
- Maintenance: jadwal tanggal/kilometer, pajak, asuransi, KIR, serta reminder.
- Keuangan/Laporan: cashflow aktual dipisahkan dari revenue booking dan piutang; export CSV, Excel, PDF.

## Storage

Bucket yang dibuat migration:

`vehicle-images`, `vehicle-documents`, `customer-documents`, `payment-proofs`, `expense-receipts`, `trip-photos`, `invoices`, dan `maintenance-documents`.

Endpoint `/api/uploads` menerima JPG, PNG, WebP, atau PDF maksimal 10 MB. Validasi MIME, ukuran, autentikasi, organisasi, dan policy storage diterapkan sebelum URL bertanda tangan dibuat.

## WhatsApp

Adapter berada di `lib/services/whatsapp.ts`. Default `WHATSAPP_MODE=mock`: permintaan diterima tetapi tidak mengirim pesan nyata. Mode production baru aktif jika URL, token, dan sender ID provider sudah dikonfigurasi. Respons selalu menyertakan flag `mock` agar aplikasi tidak mengklaim pesan terkirim pada mode development.

## Testing dan verifikasi

```bash
npm run typecheck
npm test
npm run build
```

Test mencakup total booking, pembayaran disetujui, sisa tagihan, status lunas/DP/jatuh tempo, bentrok interval, transisi approval pengeluaran, pembentukan cashflow, role permission, dan isolasi trip driver. QA visual telah dilakukan pada desktop 1280 px dan mobile 375 px.

## Deploy ke Vercel

1. Push repository ke GitHub/GitLab/Bitbucket.
2. Import project ke Vercel; framework akan terdeteksi sebagai Next.js.
3. Tambahkan seluruh environment variable, gunakan URL Supabase production.
4. Jalankan `supabase db push` sebelum traffic production diarahkan.
5. Tambahkan domain Vercel/production ke Supabase Authentication > URL Configuration.
6. Set `NEXT_PUBLIC_APP_URL` ke domain production dan lakukan redeploy.
7. Aktifkan backup database, Point-in-Time Recovery sesuai paket, dan rotasi secret berkala.

Job terjadwal untuk notifikasi jatuh tempo dapat memanggil `select public.create_due_notifications();` melalui Supabase Cron/pg_cron. Jalankan memakai role server yang dibatasi dan monitor hasil job.

## Catatan keamanan dependensi

Next.js dan jsPDF telah dinaikkan ke rilis aman terbaru saat build. Package `xlsx` memenuhi kebutuhan kompatibilitas SheetJS tetapi memiliki advisory upstream tanpa patch pada registry npm. Endpoint hanya mengekspor data internal yang dibentuk server dan tidak memproses workbook unggahan. Pantau advisory SheetJS dan migrasikan ke rilis/vendor build yang telah diperbaiki ketika tersedia.
