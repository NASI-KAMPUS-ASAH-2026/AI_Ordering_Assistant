# AI Ordering Assistant — Nasi Kampus Samarinda

AI Ordering Assistant adalah layanan chatbot berbasis Artificial Intelligence yang membantu pelanggan memahami prosedur pemesanan makanan melalui website Nasi Kampus Samarinda.

Sistem ini menggunakan pendekatan **Hybrid AI**, yaitu menggabungkan Gemini API untuk klasifikasi intent dengan Knowledge Base sebagai sumber jawaban resmi.

AI tidak menghasilkan instruksi bisnis secara bebas. Jawaban pelanggan dikontrol melalui Knowledge Base yang telah ditentukan.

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

| Technology | Description |
|---|---|
| Node.js | JavaScript Runtime |
| Express.js | REST API Framework |
| Google Gemini API | AI Intent Classification |
| Gemini 3.1 Flash-Lite | AI Model |
| @google/genai | Google GenAI SDK |
| dotenv | Environment Configuration |
| express-rate-limit | API Rate Limiting |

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

Evaluasi menggunakan 12 test case:

| Category | Test Cases |
|---|---:|
| ORDERING_GUIDANCE | 6 |
| OUT_OF_SCOPE | 6 |
| Total | 12 |

**Evaluation Result:**

| Metric | Result |
|---|---:|
| Total Test | 12 |
| Correct | 12 |
| Incorrect | 0 |
| Failed | 0 |
| Accuracy | 100.00% |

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

## 15. Development Responsibility

### AI Engineer

Bertanggung jawab atas:

- Gemini API integration.
- Intent classification.
- Knowledge Base.
- Chatbot handler.
- AI service API.
- AI testing.
- Dokumentasi AI service.

### Fullstack Developer

Bertanggung jawab atas:

- Integrasi backend utama dengan AI service.
- Integrasi frontend chatbot.
- API communication.
- UI/UX chatbot.
- Error handling pada aplikasi utama.
- End-to-end testing.
- Deployment dan konfigurasi environment.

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
| Fullstack Integration | Pending |
| End-to-End Testing | Pending |

---

## 17. Contact and Handover

Project: AI Ordering Assistant

Business: Nasi Kampus Samarinda

Role: AI Engineer

Status: Ready for Fullstack Integration

**Next Development Phase:**

Integrasi AI Ordering Assistant dengan backend utama dan frontend website Nasi Kampus Samarinda.

---

**AI Ordering Assistant — Nasi Kampus Samarinda**

*Hybrid AI-Based Customer Ordering Guidance System*
