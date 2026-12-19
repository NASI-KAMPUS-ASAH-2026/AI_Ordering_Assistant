# AI Ordering Assistant — Nasi Kampus Samarinda

AI Ordering Assistant adalah layanan chatbot berbasis Artificial Intelligence yang membantu pelanggan memahami prosedur pemesanan makanan melalui website Nasi Kampus Samarinda.

Sistem ini menggunakan pendekatan **Hybrid AI**, yaitu menggabungkan Gemini API untuk klasifikasi intent dengan Knowledge Base sebagai sumber jawaban resmi.

AI tidak menghasilkan instruksi bisnis secara bebas. Jawaban pelanggan dikontrol melalui Knowledge Base yang telah ditentukan.

---

## Data Sources & References

AI Ordering Assistant menggunakan Gemini API untuk melakukan klasifikasi intent dan Knowledge Base internal sebagai sumber informasi resmi mengenai prosedur pemesanan Nasi Kampus Samarinda.

### A. Data Sources

| Source | Description | Usage |
|---|---|---|
| Internal Business Knowledge Base | Informasi dan prosedur resmi pemesanan Nasi Kampus Samarinda. | Sumber jawaban chatbot untuk pertanyaan pelanggan. |
| Business Ordering Information | Informasi mengenai pemilihan produk, keranjang belanja, checkout, dan konfirmasi pesanan melalui WhatsApp. | Referensi penyusunan jawaban dan panduan pemesanan. |
| Custom Intent Test Cases | Kumpulan pertanyaan pengujian yang disusun untuk mengevaluasi klasifikasi intent. | Menguji kategori `ORDERING_GUIDANCE` dan `OUT_OF_SCOPE`. |
| Google Gemini API | API model AI proprietary dari Google. | Mengklasifikasikan maksud pertanyaan pelanggan. |

### B. Data Privacy and Usage

- Knowledge Base menggunakan informasi operasional dan prosedur pemesanan Nasi Kampus Samarinda.
- Pertanyaan pelanggan diproses melalui backend AI sebelum dikirimkan ke Gemini API.
- API Key disimpan pada environment variable dan tidak ditempatkan pada frontend.
- Data pengujian intent menggunakan pertanyaan yang disusun untuk kebutuhan evaluasi.
- Informasi pribadi pelanggan tidak digunakan sebagai dataset pelatihan model dalam implementasi yang didokumentasikan saat ini.
- Jawaban chatbot dikontrol melalui Knowledge Base untuk menjaga konsistensi informasi bisnis.

**Note:** AI Ordering Assistant tidak menggunakan dataset publik eksternal atau dataset pelatihan Machine Learning khusus. Sistem menggunakan Gemini API untuk klasifikasi intent dan Knowledge Base internal sebagai sumber jawaban.

---

## 1. Features

- AI-powered Intent Classification.
- Menggunakan Google Gemini 3.1 Flash-Lite.
- Hybrid AI dengan Knowledge Base.
- Mendukung pertanyaan mengenai prosedur pemesanan makanan.
- Menangani pertanyaan di luar konteks (Out of Scope).
- REST API menggunakan Express.js.
- Input validation.
- Error handling.
- Rate limiting.
- JSON response format.

---

## 2. Technology Stack

| Technology / Library | Usage | Official Reference |
|---|---|---|
| Node.js | JavaScript runtime. | https://nodejs.org/ |
| Express.js | Framework REST API. | https://expressjs.com/ |
| Google Gemini API | Layanan AI untuk klasifikasi intent. | https://ai.google.dev/gemini-api/docs |
| Gemini 3.1 Flash-Lite | Model AI yang digunakan untuk klasifikasi intent. | https://ai.google.dev/gemini-api/docs |
| @google/genai | SDK untuk komunikasi dengan Gemini API. | https://www.npmjs.com/package/@google/genai |
| dotenv | Pengelolaan environment variables. | https://www.npmjs.com/package/dotenv |
| express-rate-limit | Middleware pembatasan jumlah request API. | https://www.npmjs.com/package/express-rate-limit |

---

## 3. System Architecture

Sistem menggunakan pendekatan Hybrid AI.

```text
CUSTOMER QUESTION
       |
       v
EXPRESS API
       |
       v
CHATBOT HANDLER
       |
       v
INTENT CLASSIFIER
       |
       v
GEMINI 3.1 FLASH-LITE
       |
       v
INTENT RESULT
       |
       v
KNOWLEDGE BASE
       |
       v
CONTROLLED RESPONSE
       |
       v
JSON RESPONSE
```

### Available Intents

| Intent | Description |
|---|---|
| ORDERING_GUIDANCE | Pertanyaan mengenai cara melakukan pemesanan makanan |
| OUT_OF_SCOPE | Pertanyaan di luar konteks layanan pemesanan |

### Hybrid AI Workflow

1. Pelanggan mengirimkan pertanyaan.
2. Gemini mengklasifikasikan intent.
3. Sistem memvalidasi hasil klasifikasi.
4. Knowledge Base menentukan jawaban berdasarkan intent.
5. Chatbot mengirimkan jawaban dalam format JSON.

---

## 4. Project Structure

```text
ai-ordering-assistant/
│
├── node_modules/
│
├── .env
├── .env.example
├── .gitignore
│
├── package.json
├── package-lock.json
│
├── server.js
├── chatbot.js
├── intent-classifier.js
├── knowledge-base.js
│
├── index.js
├── test-chatbot.js
├── test-offline.js
└── test-cases.js
```

### File Description

| File | Description |
|---|---|
| `server.js` | Express server dan REST API endpoints |
| `chatbot.js` | Menghubungkan intent classifier dengan knowledge base |
| `intent-classifier.js` | Mengklasifikasikan pertanyaan menggunakan Gemini |
| `knowledge-base.js` | Menyimpan jawaban resmi chatbot |
| `index.js` | Script pengujian koneksi Gemini |
| `test-chatbot.js` | Pengujian chatbot |
| `test-offline.js` | Pengujian tanpa memanggil Gemini API |
| `test-cases.js` | Evaluasi klasifikasi intent |
| `.env` | Environment variables |
| `.env.example` | Template environment variables |

---

## 5. Requirements

Pastikan perangkat sudah memiliki:

- Node.js versi 18 atau lebih baru.
- npm.
- Google Gemini API Key.
- Git.

Disarankan menggunakan Node.js versi LTS yang masih didukung.

---

## 6. Installation

Clone repository:

```bash
git clone REPOSITORY_URL
```

Masuk ke folder project:

```bash
cd ai-ordering-assistant
```

Install dependencies:

```bash
npm install
```

---

## 7. Environment Configuration

Buat file `.env` pada root project.

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
PORT=3001
```

### Environment Variables

| Variable | Description | Default |
|---|---|---|
| GEMINI_API_KEY | Google Gemini API Key | Required |
| PORT | Port Express server | 3001 |

Gunakan `.env.example` sebagai template konfigurasi.

**Security Notes:**

- Jangan mengunggah `.env` ke GitHub.
- Jangan membagikan Gemini API Key.
- Jangan menempatkan API Key pada frontend.
- Semua pemanggilan Gemini API dilakukan dari backend AI.

---

## 8. Running the Application

Jalankan development server:

```bash
npm run dev
```

Output:

```text
AI Ordering Assistant berjalan di port 3001
```

Service berjalan pada:

```text
http://localhost:3001
```

### Health Check

Endpoint:

```http
GET /health
```

URL:

```text
http://localhost:3001/health
```

Expected Response:

```json
{
  "success": true,
  "service": "AI Ordering Assistant",
  "status": "running"
}
```

---

## 9. API Documentation

### POST /api/chat

Endpoint untuk mengirimkan pertanyaan pelanggan kepada AI Ordering Assistant.

**Request URL:**

```text
http://localhost:3001/api/chat
```

**Method:**

```http
POST
```

**Headers:**

```http
Content-Type: application/json
```

**Request Body:**

```json
{
  "question": "Bagaimana cara memesan makanan?"
}
```

**Successful Response:**

HTTP Status: `200 OK`

```json
{
  "success": true,
  "intent": "ORDERING_GUIDANCE",
  "answer": "Untuk memesan makanan di Nasi Kampus Samarinda, ikuti 3 langkah berikut: ..."
}
```

Isi lengkap `answer` berasal dari Knowledge Base.

### Example: Out of Scope

Request:

```json
{
  "question": "Bagaimana cara belajar Python?"
}
```

Expected intent:

```text
OUT_OF_SCOPE
```

Response:

```json
{
  "success": true,
  "intent": "OUT_OF_SCOPE",
  "answer": "Maaf, saya adalah AI Ordering Assistant Nasi Kampus Samarinda. ..."
}
```

---

## 10. Validation and Error Handling

Sistem memiliki mekanisme validasi dan error handling.

| HTTP Status | Condition | Description |
|---|---|---|
| 200 | Success | Request berhasil |
| 400 | Bad Request | Input kosong atau JSON tidak valid |
| 413 | Payload Too Large | Request melebihi batas ukuran |
| 429 | Too Many Requests | Rate limit terlampaui |
| 500 | Internal Server Error | Kesalahan server |
| 503 | Service Unavailable | Layanan AI mengalami gangguan |

### Empty Input

Request:

```json
{
  "question": ""
}
```

Response:

```json
{
  "success": false,
  "error": "Pertanyaan tidak boleh kosong."
}
```

### Maximum Character Validation

Batas pertanyaan:

```text
1000 characters
```

Response:

```json
{
  "success": false,
  "error": "Pertanyaan maksimal 1000 karakter."
}
```

### Rate Limiting

Konfigurasi saat ini:

- Maksimal 20 request.
- Window: 60 detik.
- Diterapkan pada endpoint `/api/chat`.

Response ketika batas terlampaui:

```json
{
  "success": false,
  "error": "Terlalu banyak permintaan. Silakan coba lagi nanti."
}
```

Catatan: Rate limiter menggunakan memory store secara default. Untuk deployment multi-instance, gunakan shared store seperti Redis.

---

## 11. Testing

Project menyediakan beberapa file pengujian.

### A. Offline Testing

Jalankan:

```bash
node test-offline.js
```

Pengujian meliputi:

- Knowledge Base response.
- Fallback response.
- Invalid intent.
- Empty input.
- Whitespace input.

### B. Chatbot Testing

Jalankan:

```bash
node test-chatbot.js
```

Pengujian dilakukan untuk memeriksa respons chatbot menggunakan Gemini API.

### C. Intent Classification Evaluation

Jalankan:

```bash
node test-cases.js
```
### D. Detailed Testing Results

Pengujian dilakukan untuk memastikan seluruh komponen AI Ordering Assistant berjalan sesuai kebutuhan, mulai dari klasifikasi intent, pengambilan jawaban Knowledge Base, validasi input, hingga keamanan endpoint API.

| **Alur / aspek diuji** | **Skenario dan hasil diharapkan** | **Hasil aktual / bukti** | **Kendala / tindak lanjut** |
|---|---|---|---|
| Gemini API Connection | Menguji koneksi antara AI service dengan Gemini API. Sistem diharapkan dapat mengirimkan permintaan dan menerima respons model. | **Lulus.** Gemini 3.1 Flash-Lite berhasil digunakan untuk melakukan klasifikasi intent. | Model sebelumnya mengalami keterbatasan kuota API (HTTP 429). Model dialihkan ke Gemini 3.1 Flash-Lite dan pengujian berhasil dilanjutkan. |
| Intent Classification — ORDERING_GUIDANCE | Mengirimkan pertanyaan terkait prosedur pemesanan makanan. Sistem diharapkan mengidentifikasi intent `ORDERING_GUIDANCE`. | **Lulus.** Seluruh 6 test case kategori ORDERING_GUIDANCE berhasil diklasifikasikan sesuai expected intent. | Tidak ditemukan kendala pada 6 test case yang diuji. |
| Intent Classification — OUT_OF_SCOPE | Mengirimkan pertanyaan di luar konteks pemesanan. Sistem diharapkan mengidentifikasi intent `OUT_OF_SCOPE`. | **Lulus.** Seluruh 6 test case kategori OUT_OF_SCOPE berhasil diklasifikasikan sesuai expected intent. | Tidak ditemukan kesalahan klasifikasi pada 6 test case yang diuji. |
| Intent Classification Evaluation | Menjalankan evaluasi terhadap 12 test case untuk mengukur ketepatan klasifikasi intent. | **Lulus.** Diperoleh 12 jawaban benar, 0 salah, dan 0 gagal dengan akurasi pengujian sebesar 100%. | Evaluasi masih terbatas pada 12 test case. Perlu penambahan variasi pertanyaan untuk menguji performa pada input yang lebih beragam. |
| Knowledge Base Response | Memastikan sistem memberikan jawaban resmi sesuai intent yang telah diklasifikasikan. | **Lulus.** Jawaban untuk `ORDERING_GUIDANCE` dan `OUT_OF_SCOPE` berhasil diambil dari Knowledge Base. | Tidak ditemukan kendala pada pengujian respons Knowledge Base. |
| Fallback Response | Menguji respons ketika intent tidak dikenali atau tidak tersedia dalam Knowledge Base. | **Lulus.** Sistem berhasil memberikan jawaban fallback melalui Knowledge Base ketika intent tidak ditemukan. | Tidak ditemukan kendala pada skenario fallback yang diuji. |
| Empty Input Validation | Mengirimkan pertanyaan kosong. Sistem diharapkan menolak input dan memberikan pesan kesalahan. | **Lulus.** Input kosong berhasil ditolak dengan pesan `Pertanyaan tidak boleh kosong.` dan HTTP 400. | Tidak ditemukan kendala pada validasi input kosong. |
| Whitespace Input Validation | Mengirimkan pertanyaan yang hanya berisi spasi. Sistem diharapkan mengenali input sebagai pertanyaan kosong dan menolaknya. | **Lulus.** Input yang hanya berisi whitespace berhasil ditolak pada pengujian offline. | Tidak ditemukan kendala pada validasi whitespace. |
| Invalid JSON Handling | Mengirimkan request dengan format JSON yang tidak valid. Sistem diharapkan mengembalikan HTTP 400. | **Lulus.** Server berhasil mengembalikan HTTP 400 dengan pesan `Format JSON tidak valid.` | Tidak ditemukan kendala pada penanganan JSON tidak valid. |
| Payload Size Validation | Mengirimkan request dengan ukuran payload melebihi batas 10 KB. Sistem diharapkan mengembalikan HTTP 413. | **Lulus.** Penanganan payload terlalu besar telah diuji dan menghasilkan HTTP 413. | Tidak ditemukan kendala pada skenario pengujian payload yang dilakukan. |
| Rate Limiting | Mengirimkan request berulang kali dalam rentang 60 detik. Sistem diharapkan membatasi maksimal 20 request. | **Lulus.** Pengujian burst menghasilkan HTTP 200 pada request 1–20 dan HTTP 429 pada request ke-21. | Pengujian awal melalui endpoint chatbot dipengaruhi durasi pemanggilan Gemini. Pengujian isolasi dilakukan menggunakan endpoint sementara untuk memastikan rate limiter bekerja. Endpoint pengujian sementara perlu dihapus setelah pengujian. |
| Health Check | Mengakses endpoint `GET /health` untuk memeriksa status layanan. | **Lulus.** Endpoint mengembalikan HTTP 200 dengan informasi service `AI Ordering Assistant` dan status `running`. | Tidak ditemukan kendala pada health check. |
| Chat API Request | Mengirimkan pertanyaan pelanggan melalui `POST /api/chat`. Sistem diharapkan mengembalikan respons JSON berisi status, intent, dan jawaban. | **Lulus.** Request berhasil diproses dengan HTTP 200 dan menghasilkan intent serta jawaban dari Knowledge Base. | Tidak ditemukan kendala pada request normal yang diuji. |
| AI Service Error Handling | Menguji penanganan ketika layanan AI mengalami gangguan. Sistem diharapkan memberikan respons kegagalan yang sesuai. | **Implementasi tersedia.** Chatbot memiliki mekanisme penanganan error dan respons kegagalan layanan. | Perlu pengujian tambahan untuk memastikan seluruh jenis kegagalan Gemini API ditangani dengan benar. |

### E. Testing Summary

Berdasarkan pengujian yang telah dilakukan, AI Ordering Assistant berhasil menjalankan fungsi utama klasifikasi intent, pengambilan jawaban dari Knowledge Base, validasi input, serta penanganan request API.

Hasil evaluasi klasifikasi intent menunjukkan:

| Category | Test Cases |
|---|---:|
| ORDERING_GUIDANCE | 6 |
| OUT_OF_SCOPE | 6 |
| Total | 12 |

| **Evaluation Metric** | **Result** |
|---|---:|
| Total Test Cases | 12 |
| Correct | 12 |
| Incorrect | 0 |
| Failed | 0 |
| Accuracy | **100.00%** |

Model: Gemini 3.1 Flash-Lite.

Catatan: Hasil tersebut merupakan hasil pengujian pada 12 test case yang disiapkan, bukan jaminan akurasi untuk semua kemungkinan input.

---

## 12. Integration with Fullstack Backend

AI Ordering Assistant berjalan sebagai service terpisah dari backend utama Nasi Kampus.

Backend utama cukup mengirimkan HTTP request ke AI service.

### Integration Endpoint

```http
POST http://localhost:3001/api/chat
```

### Example Node.js Integration

```javascript
const response = await fetch(
  'http://localhost:3001/api/chat',
  {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      question: 'Bagaimana cara memesan makanan?'
    })
  }
);

const result = await response.json();

if (!response.ok) {
  throw new Error(
    result.error || 'AI service error'
  );
}

console.log(result.answer);
```

### Integration Flow

```text
CUSTOMER
   |
   v
FRONTEND WEBSITE
   |
   v
MAIN BACKEND
   |
   v
AI ORDERING ASSISTANT
   |
   v
GEMINI API
   |
   v
INTENT CLASSIFIER
   |
   v
KNOWLEDGE BASE
   |
   v
AI RESPONSE
   |
   v
MAIN BACKEND
   |
   v
FRONTEND WEBSITE
```

### Important Integration Notes

1. AI service harus berjalan agar backend utama dapat mengaksesnya.
2. Backend utama menggunakan URL AI service melalui environment variable.
3. Jangan memanggil Gemini API secara langsung dari frontend.
4. Frontend hanya menerima jawaban melalui backend utama.
5. Saat deployment, ganti `localhost:3001` dengan alamat AI service yang dapat dijangkau backend utama.

---

## 13. System Limitations

AI Ordering Assistant memiliki batasan berikut:

- Hanya memberikan informasi mengenai prosedur pemesanan.
- Tidak membuat pesanan.
- Tidak mengelola keranjang belanja.
- Tidak memproses pembayaran.
- Tidak memverifikasi pembayaran.
- Tidak mengubah status pesanan.
- Tidak mengakses database transaksi.
- Tidak mengelola aktivitas Admin atau Dapur.

### Official Ordering Flow

Prosedur pemesanan yang dijelaskan AI:

1. Customer membuka website Nasi Kampus.
2. Customer memilih produk.
3. Customer memasukkan produk ke keranjang dan melakukan checkout.
4. Setelah checkout, customer menekan tombol WhatsApp pada website.
5. Customer mengikuti instruksi pembayaran dari Admin.

Menekan tombol WhatsApp tidak berarti pembayaran telah diverifikasi.

---

## 14. Security Notes

- API Key disimpan pada environment variable.
- Gemini API hanya dipanggil dari backend.
- Input pelanggan divalidasi sebelum diproses.
- Request dibatasi menggunakan express-rate-limit.
- Jawaban bisnis diambil dari Knowledge Base.
- Error internal tidak ditampilkan secara langsung kepada pelanggan.

Untuk deployment production, pertimbangkan penggunaan HTTPS, shared rate-limit storage, monitoring, dan pengaturan timeout antar-service.

---

## 15. Permasalahan yang Diselesaikan

Dalam operasional Nasi Kampus Samarinda, pelanggan membutuhkan informasi yang jelas mengenai prosedur pemesanan makanan melalui website. Namun, pelanggan yang belum memahami alur pemesanan berpotensi mengalami kebingungan ketika memilih produk, menggunakan keranjang belanja, melakukan checkout, hingga melanjutkan konfirmasi pesanan melalui WhatsApp.

Selain itu, pertanyaan mengenai prosedur pemesanan dapat berulang kali disampaikan kepada Admin. Kondisi ini berpotensi menambah beban komunikasi Admin, terutama ketika harus menjawab pertanyaan pelanggan yang sebenarnya memiliki jawaban dan prosedur yang sama.

Permasalahan lainnya adalah kebutuhan untuk memastikan bahwa informasi yang diberikan kepada pelanggan tetap sesuai dengan prosedur resmi Nasi Kampus Samarinda. Penggunaan chatbot yang menghasilkan jawaban secara bebas berisiko memberikan informasi yang tidak sesuai dengan aturan atau alur operasional usaha.

Untuk mengatasi permasalahan tersebut, dikembangkan AI Ordering Assistant, yaitu layanan chatbot berbasis Artificial Intelligence dengan pendekatan Hybrid AI. Sistem memanfaatkan Gemini API untuk mengklasifikasikan maksud pertanyaan pelanggan (intent classification), kemudian menggunakan Knowledge Base sebagai sumber jawaban resmi yang telah ditentukan.

Dengan pendekatan tersebut, chatbot dapat membantu pelanggan memperoleh panduan pemesanan secara lebih cepat, memberikan jawaban yang konsisten berdasarkan informasi usaha, serta menolak pertanyaan yang berada di luar konteks layanan Nasi Kampus Samarinda.

Target Pengguna: Pelanggan Nasi Kampus Samarinda dan Admin sebagai pihak yang terbantu dalam mengurangi pertanyaan berulang.

Tujuan Penyelesaian Masalah:

Membantu pelanggan memahami prosedur pemesanan makanan melalui website.

Memberikan panduan pemesanan secara cepat dan konsisten.

Mengurangi pertanyaan berulang yang harus dijawab secara manual oleh Admin.

Memastikan jawaban chatbot sesuai dengan Knowledge Base dan prosedur resmi usaha.

Membatasi respons chatbot agar tetap relevan dengan konteks layanan Nasi Kampus Samarinda.

---

## 16. Project Status

| Component | Status |
|---|---|
| Gemini API Integration | Completed |
| Intent Classifier | Completed |
| Knowledge Base | Completed |
| Chatbot Handler | Completed |
| Express API | Completed |
| Input Validation | Tested |
| Error Handling | Tested |
| Rate Limiting | Tested |
| Intent Evaluation | 12/12 PASS |

---

**AI Ordering Assistant — Nasi Kampus Samarinda**

*Hybrid AI-Based Customer Ordering Guidance System*
