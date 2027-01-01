---
title: "Memahami IDOR dan Broken Object Level Authorization pada REST API"
date: 2026-12-31T23:00:00+07:00
author: "Dsynesia"
tags: ["web-security", "pentesting", "blue-team"]
categories: ["Web Security", "Cybersecurity"]
description: "Bedah teknikal mendalam tentang kerentanan IDOR dan Broken Object Level Authorization pada REST API, mulai dari anatomi otorisasi, variasi celah pada nested resource dan body JSON, penerapan policy layer, Row Level Security PostgreSQL, hingga pengujian otomatis."
cover:
  image: "/images/idor-bola-api.jpg"
  alt: "Memahami IDOR dan Broken Object Level Authorization pada REST API"
  caption: "Mencegah kebocoran lintas akun pada REST API melalui ownership check, policy layer, dan Row Level Security."
  relative: false
draft: false
ShowToc: true
TocOpen: false
---

Insecure Direct Object Reference (IDOR) atau yang dalam klasifikasi OWASP API Security Top 10 disebut Broken Object Level Authorization (BOLA) adalah kerentanan otorisasi yang terjadi ketika sebuah endpoint API mengizinkan pengguna mengakses, mengubah, atau menghapus objek milik pengguna lain hanya dengan mengganti pengenal objek pada permintaan HTTP. Pengenal tersebut dapat berupa bilangan bulat berurutan seperti `1042`, kode transaksi, nama file faktur, maupun UUID yang dikirim melalui path URL, query string, header, atau body JSON.

BOLA bertahan di peringkat pertama daftar risiko keamanan API karena celah ini tidak bisa ditangkap oleh alat pemindai statis biasa atau firewall aplikasi web standar. Sebuah permintaan ke `/api/orders/1042` dengan token login yang sah terlihat identik secara sintaksis dengan lalu lintas normal. Satu-satunya pembeda antara permintaan sah dan pelanggaran privasi berada di dalam logika bisnis server, yaitu apakah pemilik objek `1042` memang sama dengan identitas akun di dalam token autentikasi.

---

## Anatomi Otorisasi pada REST API

Banyak kebocoran data pada backend modern berawal dari anggapan keliru bahwa middleware autentikasi sudah cukup untuk melindungi sebuah endpoint. Pada arsitektur API yang sehat, setiap permintaan yang menyentuh data sensitif idealnya melewati tiga lapisan pemeriksaan yang berbeda secara fungsi.

```text
Permintaan HTTP Masuk (GET /api/orders/1042 + Bearer Token)
  |
  v
[1. Authentication]
  Apakah token valid dan belum kedaluwarsa? -> Ya (user_id = 15, role = customer)
  |
  v
[2. Function Level Authorization]
  Apakah role "customer" boleh mengakses endpoint detail pesanan? -> Ya
  |
  v
[3. Object Level Authorization]
  Apakah pesanan #1042 benar-benar milik user_id = 15?
    |
    +--> Tidak diperiksa oleh backend -> Celah IDOR / BOLA (200 OK bocor lintas akun)
    +--> Diperiksa dengan benar       -> Ditolak (404 Not Found / 403 Forbidden)
```

Kegagalan pada lapisan kedua dikenal sebagai Broken Function Level Authorization (BFLA), contohnya ketika akun biasa bisa memanggil endpoint administratif seperti `DELETE /api/admin/users/9`. Sementara itu, kegagalan pada lapisan ketiga adalah BOLA atau IDOR, yaitu ketika akun yang memang berhak menggunakan fitur tersebut dapat membaca atau memanipulasi rekaman data milik pengguna lain karena tidak ada ikatan kepemilikan pada level objek.

---

## Variasi Pola IDOR yang Sering Terjadi di Backend

Dalam pengembangan aplikasi nyata, IDOR tidak hanya muncul pada pola sederhana seperti mengganti angka di ujung URL pada permintaan `GET`. Celah yang sama kerap bersembunyi di payload JSON, query parameter pelaporan, relasi tabel bertingkat, hingga penyimpanan file statis.

### 1. IDOR pada Path Parameter Endpoint Baca

Bentuk paling klasik muncul pada endpoint yang mengambil detail satu entitas berdasarkan parameter rute. Pada contoh Express dan PostgreSQL berikut, middleware `requireAuth` sudah memverifikasi JWT dan menaruh data sesi ke `req.user`, tetapi handler rute langsung mengeksekusi query berdasarkan `req.params.orderId`.

```javascript
app.get('/api/orders/:orderId', requireAuth, async (req, res) => {
  const orderId = Number(req.params.orderId)

  const result = await db.query(
    'SELECT id, user_id, total_amount, shipping_address, phone, status FROM orders WHERE id = $1',
    [orderId]
  )

  if (result.rows.length === 0) {
    return res.status(404).json({ error: 'Pesanan tidak ditemukan' })
  }

  return res.json(result.rows[0])
})
```

Ketika akun dengan `user_id = 15` mengirim permintaan memakai token valid miliknya ke pesanan milik `user_id = 88`, seluruh perlindungan autentikasi dan *parameterized query* tetap terlewati dengan mulus.

```http
GET /api/orders/1042 HTTP/1.1
Host: api.example.local
Authorization: Bearer <jwt_milik_user_15>
```

Server merespons dengan status `200 OK` dan menyerahkan informasi pribadi milik pelanggan lain.

```json
{
  "id": 1042,
  "user_id": 88,
  "total_amount": 1450000,
  "shipping_address": "Jl. Merdeka No. 14, Bandung",
  "phone": "081200009911",
  "status": "paid"
}
```

### 2. IDOR pada Request Body dan Operasi Mutasi

Kerentanan yang dampaknya jauh lebih merusak terjadi pada metode `POST`, `PUT`, `PATCH`, dan `DELETE`. Kesalahan umum di sini adalah mempercayai field `user_id` atau `owner_id` yang ikut dikirim oleh frontend di dalam body JSON. Hal ini sering terjadi ketika pengembang memanfaatkan ulang DTO atau model input yang sama antara panel admin dan aplikasi pengguna.

```javascript
// Rentan karena ownerId diambil dari body permintaan klien
app.patch('/api/orders/:orderId/cancel', requireAuth, async (req, res) => {
  const orderId = Number(req.params.orderId)
  const ownerId = Number(req.body.user_id)

  const result = await db.query(
    'UPDATE orders SET status = $1 WHERE id = $2 AND user_id = $3 RETURNING id, status',
    ['cancelled', orderId, ownerId]
  )

  if (result.rows.length === 0) {
    return res.status(404).json({ error: 'Pesanan tidak ditemukan' })
  }

  return res.json(result.rows[0])
})
```

Sekalipun query sudah menuliskan klausa `AND user_id = $3`, klausa tersebut menjadi tidak bermakna karena nilai `$3` dikendalikan langsung oleh pengirim permintaan melalui payload JSON. Kondisi serupa juga muncul pada fitur pembuatan alamat atau metode pembayaran (`POST /api/addresses`) yang langsung memasukkan `req.body.user_id` ke tabel tanpa menimpanya dengan `req.user.id`, sehingga satu akun dapat menyuntikkan alamat pengiriman baru ke dalam profil akun lain.

### 3. IDOR pada Nested Resource di Sistem Multi-Tenant

Pada aplikasi SaaS atau sistem kerja tim yang memiliki struktur bertingkat seperti organisasi, proyek, dan dokumen, celah BOLA sering muncul dalam bentuk *parent-child mismatch*. Perhatikan rute `/api/organizations/:orgId/files/:fileId`. Middleware mungkin sudah memeriksa bahwa akun yang login adalah anggota sah dari organisasi `5`, tetapi handler gagal memverifikasi bahwa `fileId = 900` benar-benar berada di bawah organisasi `5`.

```javascript
// Middleware hanya memeriksa keanggotaan orgId, bukan kepemilikan fileId
app.get(
  '/api/organizations/:orgId/files/:fileId',
  requireAuth,
  requireOrgMember,
  async (req, res) => {
    const fileId = Number(req.params.fileId)

    const result = await db.query(
      'SELECT id, name, storage_key, org_id FROM files WHERE id = $1',
      [fileId]
    )

    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'File tidak ditemukan' })
    }

    return res.json(result.rows[0])
  }
)
```

Dalam skenario ini, anggota organisasi `5` cukup memanggil `/api/organizations/5/files/900`. Middleware `requireOrgMember` menyetujui permintaan karena pengguna memang anggota organisasi `5`, lalu query langsung mengambil `fileId = 900` milik organisasi `12` tanpa mengikatnya pada `org_id = $2`.

### 4. IDOR pada Query String, Export Laporan, dan File Statis

Banyak aplikasi mengamankan halaman detail utama tetapi lupa melindungi endpoint pendukung. Endpoint ekspor laporan seperti `GET /api/reports/transactions?account_id=88&format=csv` atau pengecekan status proses latar belakang seperti `GET /api/jobs/4412` sering kali dibuat terpisah oleh layanan *worker* tanpa konteks kepemilikan.

Celah yang sama juga sangat sering dijumpai pada file hasil unggahan atau dokumen yang digenerate otomatis, misalnya faktur PDF yang disimpan langsung di folder publik `/static/invoices/invoice-1042.pdf`. Karena file dilayani langsung oleh web server seperti Nginx atau bucket publik tanpa melewati lapisan autentikasi aplikasi, siapa pun yang menebak polanya dapat mengunduh dokumen pelanggan lain tanpa perlu login sama sekali.

---

## Strategi Perbaikan Berlapis di Sisi Backend

Menutup celah IDOR secara konsisten membutuhkan perubahan disiplin pada cara backend membangun query, memusatkan aturan otorisasi, hingga memanfaatkan mekanisme keamanan bawaan database.

### 1. Ownership Check Langsung di Level Query Database

Aturan dasar yang tidak boleh ditawar adalah seluruh identitas aktor harus selalu diambil dari konteks autentikasi sisi server (`req.user.id` dan `req.user.organizationId`), tidak pernah dari parameter URL maupun body JSON. Pada setiap query baca maupun tulis, ikat kondisi pencarian dengan identitas pemilik tersebut secara eksplisit.

```javascript
app.get('/api/orders/:orderId', requireAuth, async (req, res) => {
  const orderId = Number(req.params.orderId)
  const currentUserId = req.user.id

  if (!Number.isInteger(orderId) || orderId <= 0) {
    return res.status(400).json({ error: 'ID pesanan tidak valid' })
  }

  const result = await db.query(
    `SELECT id, total_amount, shipping_address, status
     FROM orders
     WHERE id = $1 AND user_id = $2`,
    [orderId, currentUserId]
  )

  if (result.rows.length === 0) {
    return res.status(404).json({ error: 'Pesanan tidak ditemukan' })
  }

  return res.json(result.rows[0])
})
```

Untuk kasus *nested resource* di sistem *multi-tenant*, rantai kepemilikan harus dipastikan utuh sampai ke entitas induk di dalam query yang sama.

```javascript
app.get(
  '/api/organizations/:orgId/files/:fileId',
  requireAuth,
  requireOrgMember,
  async (req, res) => {
    const orgId = req.org.id
    const fileId = Number(req.params.fileId)

    if (!Number.isInteger(fileId) || fileId <= 0) {
      return res.status(400).json({ error: 'ID file tidak valid' })
    }

    const result = await db.query(
      `SELECT f.id, f.name, f.created_at
       FROM files f
       INNER JOIN projects p ON p.id = f.project_id
       WHERE f.id = $1 AND p.organization_id = $2`,
      [fileId, orgId]
    )

    if (result.rows.length === 0) {
      return res.status(404).json({ error: 'File tidak ditemukan' })
    }

    return res.json(result.rows[0])
  }
)
```

Pada operasi mutasi seperti pembatalan pesanan, gabungkan filter kepemilikan dengan validasi status bisnis di dalam satu pernyataan `UPDATE` atomik.

```javascript
app.patch('/api/orders/:orderId/cancel', requireAuth, async (req, res) => {
  const orderId = Number(req.params.orderId)
  const currentUserId = req.user.id

  const result = await db.query(
    `UPDATE orders
     SET status = 'cancelled', updated_at = NOW()
     WHERE id = $1 AND user_id = $2 AND status = 'pending'
     RETURNING id, status`,
    [orderId, currentUserId]
  )

  if (result.rows.length === 0) {
    return res.status(404).json({ error: 'Pesanan tidak ditemukan atau tidak dapat dibatalkan' })
  }

  return res.json(result.rows[0])
})
```

### 2. Lapisan Kebijakan Otorisasi Terpusat (Policy Layer)

Ketika sebuah aplikasi mendukung banyak peran, misalnya pemilik data, manajer tim dalam satu organisasi, serta auditor dengan hak baca saja, menuliskan logika `if` di setiap controller akan cepat menciptakan ketidakkonsistenan. Memindahkan seluruh aturan ke modul kebijakan terpusat (*policy layer*) membuat hak akses lebih mudah ditinjau, diuji secara unit, dan diterapkan seragam di seluruh endpoint.

```javascript
// policies/orderPolicy.js
export const OrderPolicy = {
  canRead(actor, order) {
    if (!actor || !order) return false
    if (actor.organizationId !== order.organization_id) return false
    if (actor.role === 'org_admin' || actor.role === 'auditor') return true
    return order.user_id === actor.id
  },

  canCancel(actor, order) {
    if (!actor || !order) return false
    if (actor.organizationId !== order.organization_id) return false
    if (order.status !== 'pending') return false
    if (actor.role === 'org_admin') return true
    return order.user_id === actor.id
  },

  canDownloadInvoice(actor, order) {
    return this.canRead(actor, order) && order.status === 'paid'
  }
}
```

Kebijakan tersebut kemudian dibungkus ke dalam middleware pemuat objek yang berjalan sebelum controller utama.

```javascript
// middleware/authorizeOrder.js
import { OrderPolicy } from '../policies/orderPolicy.js'

export function authorizeOrder(action) {
  return async (req, res, next) => {
    const orderId = Number(req.params.orderId)

    if (!Number.isInteger(orderId) || orderId <= 0) {
      return res.status(400).json({ error: 'ID pesanan tidak valid' })
    }

    const result = await db.query(
      'SELECT id, user_id, organization_id, total_amount, status, invoice_key FROM orders WHERE id = $1',
      [orderId]
    )

    const order = result.rows[0]
    const check = OrderPolicy[action]

    if (!order || !check || !check.call(OrderPolicy, req.user, order)) {
      return res.status(404).json({ error: 'Pesanan tidak ditemukan' })
    }

    req.order = order
    return next()
  }
}
```

Dengan struktur ini, seluruh rute yang berhubungan dengan pesanan cukup mendeklarasikan aksi yang dibutuhkan secara eksplisit dan mudah dibaca saat *code review*.

```javascript
app.get('/api/orders/:orderId', requireAuth, authorizeOrder('canRead'), getOrderDetail)
app.patch('/api/orders/:orderId/cancel', requireAuth, authorizeOrder('canCancel'), cancelOrder)
app.get('/api/orders/:orderId/invoice', requireAuth, authorizeOrder('canDownloadInvoice'), streamInvoice)
```

### 3. Row Level Security di PostgreSQL sebagai Jaring Pengaman Terakhir

Pada aplikasi berskala besar dengan banyak pengembang, risiko terbesar bukan ketidaktahuan terhadap IDOR, melainkan satu endpoint baru yang terburu-buru rilis dan lupa menambahkan klausa `AND organization_id = $2`. PostgreSQL menyediakan fitur *Row-Level Security* (RLS) yang memungkinkan mesin database sendiri memaksakan isolasi baris data pada setiap query.

Prinsip kerjanya sederhana. Tabel `orders` diaktifkan mode RLS-nya dan diberi kebijakan bahwa setiap baris hanya terlihat apabila `organization_id` cocok dengan variabel sesi transaksi saat itu.

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY
```

```sql
CREATE POLICY orders_org_isolation ON orders
USING (organization_id = current_setting('app.current_org_id', true)::int)
WITH CHECK (organization_id = current_setting('app.current_org_id', true)::int)
```

Pada sisi backend, setiap transaksi database menyetel konteks organisasi secara lokal menggunakan `SET LOCAL` sebelum menjalankan query bisnis. Karena bersifat lokal terhadap transaksi, nilai tersebut otomatis bersih ketika koneksi kembali ke *connection pool*.

```javascript
async function withTenantContext(orgId, callback) {
  const client = await pool.connect()
  try {
    await client.query('BEGIN')
    await client.query('SELECT set_config($1, $2, true)', ['app.current_org_id', String(orgId)])
    const result = await callback(client)
    await client.query('COMMIT')
    return result
  } catch (err) {
    await client.query('ROLLBACK')
    throw err
  } finally {
    client.release()
  }
}
```

Agar kebijakan RLS benar-benar berlaku, akun database yang dipakai aplikasi wajib berupa akun non-superuser dan bukan pemilik tabel (`NO BYPASSRLS`), selaras dengan penerapan [Prinsip Least Privilege pada Keamanan Database dan Isolasi Akun Aplikasi](https://www.dsynesia.com/posts/prinsip-least-privilege-keamanan-database/). Dengan kombinasi ini, bahkan jika ada pengembang lupa menuliskan filter tenant di query `SELECT`, PostgreSQL tetap menolak mengembalikan baris milik organisasi lain.

### 4. Mengamankan File Statis dan Dokumen dengan Penyimpanan Privat

File sensitif seperti faktur, lampiran identitas, atau ekspor laporan tidak boleh ditaruh di direktori statis publik yang dapat diakses langsung melalui URL tertebak. Simpan objek tersebut di direktori luar webroot atau di bucket penyimpanan privat seperti S3 atau Cloudflare R2. Ketika pengguna meminta `/api/orders/:orderId/invoice`, backend menjalankan middleware `authorizeOrder('canDownloadInvoice')` terlebih dahulu, lalu mengalirkan file secara langsung (*streaming*) atau menerbitkan *presigned URL* berumur singkat sekitar 60 detik yang hanya valid untuk satu objek tersebut.

---

## Miskonsepsi Umum tentang UUID dan Kode Status HTTP

Banyak tim pengembang mengira penggantian primary key numerik (`1042`) menjadi UUID v4 (`9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`) atau Hashids sudah menyelesaikan IDOR. Anggapan ini berbahaya karena UUID hanya menyulitkan enumerasi berurutan, bukan menegakkan kontrol akses.

Dalam sistem nyata, nilai UUID sangat sering terekspos melalui tautan berbagi, parameter riwayat browser, log analitik, pesan notifikasi, atau respons endpoint daftar publik yang menyertakan referensi objek terkait. Begitu sebuah UUID diketahui pihak lain sementara backend tidak menjalankan *ownership check*, kebocoran data tetap terjadi secara penuh. UUID sangat baik digunakan sebagai pelapis tambahan untuk menyembunyikan volume transaksi bisnis dan mencegah enumerasi, tetapi selalu harus berdampingan dengan verifikasi otorisasi server.

Hal lain yang sering diperdebatkan adalah pilihan antara kode status `403 Forbidden` dan `404 Not Found` saat otorisasi objek gagal. Pada API publik yang memakai ID yang dapat ditebak, mengembalikan `403` untuk objek milik orang lain dan `404` untuk objek yang belum ada secara tidak langsung menciptakan *existence oracle*, karena pengirim permintaan jadi tahu nomor transaksi mana saja yang benar-benar eksis di sistem. Mengembalikan `404 Not Found` secara seragam untuk objek yang tidak ada maupun objek milik akun lain menutup kebocoran metadata tersebut sekaligus menjaga respons API tetap ringkas.

---

## Matriks Otorisasi dan Pengujian Otomatis di CI

Sebelum menulis pengujian, tim pengembang sebaiknya memetakan matriks otorisasi sederhana untuk setiap endpoint berparameter objek. Matriks ini menjadi acuan baku bagi developer saat mengimplementasikan policy sekaligus bagi QA atau auditor keamanan saat melakukan verifikasi.

| Aktor / Kondisi Sesi | GET /api/orders/1042 | PATCH /api/orders/1042/cancel | GET /api/orders/1042/invoice |
| :--- | :--- | :--- | :--- |
| Tanpa Token (Unauthenticated) | 401 Unauthorized | 401 Unauthorized | 401 Unauthorized |
| Pemilik Pesanan (Org 1, status pending) | 200 OK | 200 OK | 404 Not Found |
| Pengguna Lain di Org 1 | 404 Not Found | 404 Not Found | 404 Not Found |
| Admin di Org 1 (status pending) | 200 OK | 200 OK | 404 Not Found |
| Admin di Org 2 (Lintas Tenant) | 404 Not Found | 404 Not Found | 404 Not Found |

Seluruh baris dalam matriks tersebut kemudian diterjemahkan langsung ke dalam *integration test* otomatis menggunakan Supertest dan Jest. Dengan menaruh skenario lintas akun dan lintas tenant di pipeline CI, setiap perubahan kode di masa depan yang tidak sengaja menghapus middleware otorisasi akan langsung gagal saat proses pengujian sebelum sempat naik ke produksi.

```javascript
import request from 'supertest'
import app from '../src/app.js'

describe('Verifikasi BOLA dan Isolasi Tenant pada REST API', () => {
  test('Pengguna biasa di organisasi sama tidak dapat membaca pesanan milik pengguna lain', async () => {
    const created = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${tokenOrg1UserB}`)
      .send({ itemId: 12, qty: 1 })

    const orderIdMilikB = created.body.id

    const response = await request(app)
      .get(`/api/orders/${orderIdMilikB}`)
      .set('Authorization', `Bearer ${tokenOrg1UserA}`)

    expect(response.status).toBe(404)
  })

  test('Backend mengabaikan user_id palsu di body JSON saat pembatalan pesanan', async () => {
    const created = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${tokenOrg1UserB}`)
      .send({ itemId: 12, qty: 1 })

    const orderIdMilikB = created.body.id

    const response = await request(app)
      .patch(`/api/orders/${orderIdMilikB}/cancel`)
      .set('Authorization', `Bearer ${tokenOrg1UserA}`)
      .send({ user_id: idOrg1UserB })

    expect(response.status).toBe(404)
  })

  test('Admin organisasi lain tetap ditolak saat mengakses pesanan lintas tenant', async () => {
    const created = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${tokenOrg1UserB}`)
      .send({ itemId: 12, qty: 1 })

    const orderIdOrg1 = created.body.id

    const response = await request(app)
      .get(`/api/orders/${orderIdOrg1}`)
      .set('Authorization', `Bearer ${tokenOrg2Admin}`)

    expect(response.status).toBe(404)
  })

  test('Nested resource mismatch antara orgId dan fileId harus ditolak', async () => {
    const response = await request(app)
      .get(`/api/organizations/${org1Id}/files/${fileIdMilikOrg2}`)
      .set('Authorization', `Bearer ${tokenOrg1UserA}`)

    expect(response.status).toBe(404)
  })
})
```

Selain pengujian di tahap pra-rilis, pemantauan di sisi produksi juga berperan penting untuk mendeteksi percobaan enumerasi objek sejak dini. Mencatat metrik lonjakan respons `404` atau `403` secara berurutan pada rute berparameter ID dari satu akun atau satu alamat IP dalam jendela waktu singkat memungkinkan tim keamanan segera mengidentifikasi aktivitas pemindaian otomatis sebelum celah yang mungkin tersembunyi di endpoint lain sempat dimanfaatkan.

Menangani IDOR dan BOLA secara tuntas tidak cukup hanya dengan menambal satu endpoint yang bermasalah. Kunci utamanya terletak pada pola desain yang konsisten, yaitu selalu mengambil identitas dari sesi server, memusatkan aturan di lapisan policy, memperkuat isolasi hingga level baris database dengan RLS, serta mengunci seluruhnya lewat pengujian otorisasi otomatis.

---

> **Disclaimer**
>
> Artikel ini disusun untuk tujuan edukasi keamanan aplikasi web dan perancangan REST API yang aman. Seluruh contoh kode, arsitektur kebijakan otorisasi, dan skenario pengujian otomatis di atas ditujukan untuk audit serta penguatan sistem yang dimiliki sendiri atau berada di bawah izin resmi.
>
> [dsynesia.com](https://www.dsynesia.com/) hadir untuk berbagi pengetahuan seputar teknologi dan cyber security secara bertanggung jawab.
