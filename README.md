# GoPay Merchant Bun.js Addon Gateway

Addon API Gateway performa tinggi berbasis **Bun.js** untuk integrasi transaksi GoPay Merchant QRIS secara stateless & otomatis.

## Fitur Utama

- **Bun.serve Performance**: Sanggup menangani throughput tinggi (100k+ transaksi/hari).
- **Stateless Proxy Engine**: Tanpa I/O disk per transaksi untuk menjamin kecepatan.
- **Interactive CLI & API Auth Flow**: Dukungan login OTP via CLI maupun HTTP API.
- **Auto Token Refresh**: Pembaruan `access_token` otomatis via cron (1 jam) & mutex lock saat HTTP 401 concurrent.
- **Static API Key Protection**: Proteksi endpoint dengan perbandingan `crypto.timingSafeEqual`.

---

## Persyaratan System

- [Bun.js](https://bun.sh) (v1.0.0+)

---

## Cara Install & Jalankan (Tanpa Source Code)

```bash
# 1. Clone repository
git clone <YOUR_REPO_URL>
cd AddonGopayMerchant

# 2. Buat file konfigurasi db.json dari contoh
cp db.json.example db.json

# 3. Jalankan Biner Mandiri Addon (Tidak Perlu Install Bun / Node.js)
chmod +x ./gopaymerchant-unofficial
./gopaymerchant-unofficial
```

---

## Memulai Authentikasi GoPay (Via API HTTP)

Karena source code CLI tidak disertakan, proses authentikasi OTP dilakukan via HTTP API:

1. **Request OTP**:
   ```bash
   curl -X POST http://localhost:3000/api/auth/request-otp \
     -H "X-API-Key: gopay_secret_api_key_12345" \
     -H "Content-Type: application/json" \
     -d '{"phone": "081270177409", "method": "otp_wa"}'
   ```

2. **Verify OTP**:
   ```bash
   curl -X POST http://localhost:3000/api/auth/verify-otp \
     -H "X-API-Key: gopay_secret_api_key_12345" \
     -H "Content-Type: application/json" \
     -d '{"otp": "1234"}'
   ```
   *Access token & Refresh token otomatis tersimpan di `db.json`.*

---

## Endpoint API

Setiap request ke endpoint terproteksi wajib menyertakan header:
`X-API-Key: <YOUR_API_KEY>` (Nilai default ada di `db.json` -> `apiKey`).

### 1. Request OTP Login
- **URL**: `POST /api/auth/request-otp`
- **Body**:
  ```json
  {
    "phone": "081170177409",
    "method": "otp_wa"
  }
  ```
  *(method optional: `otp_wa` / `otp_sms`)*

### 2. Verify OTP Login
- **URL**: `POST /api/auth/verify-otp`
- **Body**:
  ```json
  {
    "otp": "1234"
  }
  ```

### 3. Create QRIS Charge V2
- **URL**: `POST /api/charge`
- **Body**:
  ```json
  {
    "amount": 10000,
    "order_id": "TRX-10001",
    "callback_url": "https://your-app.com/api/callback"
  }
  ```

### 4. Check Transaction Status
- **URL**: `GET /api/transaction/:orderId`

### 5. Check Merchant Balance
- **URL**: `GET /api/balance`

### 6. Get Transaction History
- **URL**: `GET /api/history` atau `POST /api/history`
- **Query Params / Body (Optional)**:
  ```json
  {
    "start_time": "2025-01-01",
    "end_time": "2027-01-01",
    "size": 10
  }
  ```

### 7. Force Refresh Token
- **URL**: `POST /api/refresh`

### 8. Gopay Merchant Webhook Callback (Public)
- **URL**: `POST /api/callback/gopaymerchant`

