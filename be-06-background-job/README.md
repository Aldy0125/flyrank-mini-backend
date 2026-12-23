# BE-06 — Pemrosesan tugas di latar belakang

Ketika pengguna mengirim tugas melalui `POST /jobs`, FastAPI segera mengembalikan nomor tugas dan HTTP `202 Accepted` setelah permintaan diterima. Pengguna dapat memakai nomor itu untuk memeriksa kemajuan. Status diterima belum berarti pekerjaan sudah selesai.

## Alur tugas

1. FastAPI 0.162.0 memeriksa permintaan dengan Pydantic 2.14.2 dan menyimpan tugas di SQLite dengan status `queued`.
2. FastAPI mengirim kejadian `job.created` ke Inngest 0.5.19. Fungsi `report-api-process-background-job` mengambil tugas dan mengubah statusnya menjadi `running`.
3. Jika berhasil, hasil disimpan dan status berubah menjadi `completed`. Jika gagal, Inngest mencoba kembali sesuai pengaturan berikut.

```python
retries=3
```

Ada satu percobaan awal dan hingga tiga pengulangan. Setiap percobaan dicatat. Setelah semuanya gagal, `handle_job_failure` mengambil nomor tugas dan keterangan kesalahan, mencatat kegagalan, lalu menyimpan status `failed` dan pesannya di SQLite.

Jika klien mengulang permintaan dengan `Idempotency-Key` yang sama, API mengembalikan tugas sebelumnya. Dengan demikian, pengiriman ulang tidak menghasilkan tugas ganda.

## Struktur proyek

```text
be-06-background-job/
│
├── app/
│   ├── main.py
│   └── database.py
│
├── .gitignore
├── requirements.txt
└── README.md
```

Saat FastAPI berjalan, aplikasi membuat `jobs.db` secara lokal. Berkas ini dan folder `.venv` dikecualikan dari Git. Tabel `jobs` menyimpan pengenal `job_id` dan `idempotency_key`, pesan `message`, status `status`, hasil `result`, kesalahan `error`, serta waktu `created_at` dan `updated_at`.

## Pemasangan

Gunakan Python 3.13 dan Uvicorn 0.54.0. Buat lingkungan virtual, aktifkan, lalu pasang pustaka.

```powershell
py -3.13 -m venv .venv
```

```powershell
.\.venv\Scripts\Activate.ps1
```

```powershell
python -m pip install -r requirements.txt
```

Periksa pustaka dan bandingkan dengan keluaran yang diharapkan.

```powershell
python -m pip check
```

```text
No broken requirements found.
```

## Menjalankan dua layanan

Di terminal pertama, aktifkan lingkungan dan siapkan Inngest untuk pengembangan. Jalankan FastAPI.

```powershell
$env:INNGEST_DEV = "1"
```

```powershell
uvicorn app.main:app --reload --port 8000
```

Alamat API dan dokumentasi Swagger

```text
http://127.0.0.1:8000
```

```text
http://127.0.0.1:8000/docs
```

Di terminal PowerShell kedua, jalankan Inngest dari folder proyek.

```powershell
npx inngest-cli@latest dev -u http://localhost:8000/api/inngest
```

Buka alamat yang tercetak di terminal. Porta bawaan `8288` dapat berubah menjadi `8290` jika sedang dipakai. Inngest berkomunikasi melalui `/api/inngest`. Untuk uji awal, kejadian `test/hello` memicu `report-api-say-hello` yang menunggu lima detik lalu mengembalikan pesan.

## Contoh permintaan dan respons

### Memeriksa layanan melalui `GET /health`

Respons yang diharapkan adalah HTTP `200 OK`.

```http
GET /health
```

```json
{
  "status": "ok"
}
```

### Mengirim tugas melalui `POST /jobs`

Contoh berikut memperlihatkan permintaan, isi pesan, dan respons HTTP `202 Accepted`.

```http
POST /jobs
Content-Type: application/json
Idempotency-Key: unique-job-key
```

```json
{
  "message": "Process this background job"
}
```

```json
{
  "job_id": "generated-job-id",
  "status": "queued",
  "created": true
}
```

### Memantau tugas melalui `GET /jobs/{job_id}`

Gunakan nomor dari respons sebelumnya. Waktu yang terlihat dalam contoh akan berbeda pada setiap percobaan. Nomor yang tidak ditemukan menghasilkan HTTP `404 Not Found`.

```http
GET /jobs/{job_id}
```

```json
{
  "job_id": "generated-job-id",
  "idempotency_key": "unique-job-key",
  "message": "Process this background job",
  "status": "completed",
  "result": "Processed message: Process this background job",
  "error": null,
  "created_at": "2026-11-02T12:00:00+00:00",
  "updated_at": "2026-11-02T12:00:05+00:00"
}
```

## Hasil pengujian saat pengembangan

Pemeriksaan manual berhasil untuk kondisi layanan, penerimaan dan penyelesaian tugas, pembacaan status, penggunaan ulang nomor tugas, tiga percobaan ulang, perubahan status menjadi gagal, dan penyimpanan pesan kesalahan. Pemeriksaan kompilasi serta pustaka juga lulus.

Untuk mengulangi pemeriksaan kompilasi, dependensi, dan impor aplikasi, jalankan perintah berikut.

```powershell
python -m compileall app
```

```powershell
python -m pip check
```

```powershell
$env:INNGEST_DEV = "1"

python -c "from app.main import app, process_background_job; print('APP: PASS'); print('FUNCTION:', process_background_job.id); print('RETRIES:', process_background_job._opts.retries); print('FAILURE HANDLER:', process_background_job._on_failure_fn_id)"
```
