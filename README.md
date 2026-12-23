# BE-09 — Alur keputusan AI dengan React Flow dan Inngest

Proyek minggu ketujuh jalur Backend AI Engineering ini memungkinkan pengguna menyusun pertanyaan sebagai rangkaian simpul. Jawaban AI berupa `YES` atau `NO` menentukan simpul berikutnya. Pengguna dapat melihat kembali keputusan dan status setiap proses di **Execution History**.

## Cara kerja

1. Buat simpul di penyunting React Flow dan isi instruksi untuk setiap simpul.
2. Hubungkan cabang `YES` dan `NO` ke tujuan yang sesuai, lalu jalankan alur.
3. Inngest menjalankan tiap langkah. Aplikasi mengakses Groq melalui OpenAI SDK dan memeriksa jawaban AI sebelum mengikuti cabang yang sesuai.
4. Riwayat proses dan catatan keputusan disimpan di SQLite.

Aplikasi memeriksa identitas simpul, instruksi, sambungan, dan jawaban AI. Aplikasi juga mendeteksi siklus serta membatasi jumlah simpul dalam satu proses.

## Persiapan

Gunakan Git, npm, kunci API Groq, dan Node.js yang mendukung `node:sqlite`. Versi yang disarankan adalah Node.js 24. Antarmuka menggunakan Next.js, React, TypeScript, React Flow (`@xyflow/react`), Tailwind CSS, dan shadcn/ui.

### Salin repositori dan pasang pustaka

```bash
git clone https://github.com/Aldy0125/flyrank-mini-backend.git
cd flyrank-mini-backend/be-09-ai-decision-flow
```

```bash
npm install
```

### Atur akses Groq

Buat `.env.local` di dalam `be-09-ai-decision-flow`. Ganti nilai contoh dengan kunci API milik sendiri dan simpan hanya di komputer lokal.

```env
GROQ_API_KEY=your_groq_api_key_here
```

### Jalankan dua layanan

Dari folder proyek, jalankan Next.js di terminal pertama dan buka http://localhost:3000.

```bash
npm run dev
```

Jalankan Inngest di terminal kedua dari folder yang sama. Buka http://localhost:8288 dan biarkan kedua layanan berjalan selama pengujian.

```bash
npx inngest-cli@latest dev
```

## Rute API

| Rute | Fungsi |
|---|---|
| `POST /api/run-workflow` | Menjalankan alur |
| `GET /api/executions` | Membaca riwayat |
| `GET /api/executions/[executionId]` | Membaca rincian dan keputusan |
| `/api/inngest` | Menghubungkan aplikasi dengan Inngest |
| `/api/test-ai` | Menguji koneksi AI |

## Penyimpanan

Aplikasi membuat basis data SQLite saat penyimpanan alur pertama kali disiapkan.

```text
.data/be09.sqlite
```

Folder basis data dikecualikan dari Git. Untuk penggunaan di lingkungan produksi, siapkan penyimpanan yang bertahan saat aplikasi dijalankan ulang.

## Pemeriksaan sebelum pengumpulan

Jalankan pemeriksaan TypeScript, ESLint, lalu pembuatan versi produksi dari folder proyek.

```bash
npx tsc --noEmit
```

```bash
npm run lint
```

```bash
npm run build
```

[Repositori tugas FlyRank](https://github.com/Aldy0125/flyrank-mini-backend)
