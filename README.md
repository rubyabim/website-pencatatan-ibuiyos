1. Deskripsi Singkat Proyek

Website Pencatatan Penjualan Produk Jajanan Harian Ibu Iyos merupakan aplikasi berbasis web yang dikembangkan untuk mempermudah proses pencatatan transaksi penjualan secara digital. Sistem ini dibangun menggunakan React sebagai antarmuka (frontend), Express.js sebagai REST API (backend), dan PostgreSQL sebagai basis data untuk penyimpanan data penjualan secara terstruktur.

Aplikasi ini dirancang untuk membantu UMKM dalam melakukan pencatatan penjualan harian secara efektif, terorganisir, serta meminimalisir kesalahan pencatatan manual.

2. Latar Belakang

Proses pencatatan penjualan pada UMKM masih banyak dilakukan secara manual menggunakan buku tulis sehingga rentan hilang, tidak akurat, dan sulit dalam proses rekapitulasi harian maupun bulanan. Oleh karena itu, diperlukan suatu sistem pencatatan penjualan berbasis web untuk mempermudah proses dokumentasi, penyimpanan data, dan penyusunan laporan penjualan.

3. Tujuan Pengembangan Sistem

Tujuan pengembangan aplikasi ini adalah:

Menyediakan sistem pencatatan penjualan yang mudah digunakan oleh UMKM.

Meningkatkan efisiensi pencatatan dan penyimpanan data penjualan harian.

Menyediakan basis data terpusat yang memudahkan proses pelaporan dan analisis penjualan.

4. Manfaat Sistem

Mempermudah pencatatan transaksi penjualan harian.

Meminimalisir kesalahan perhitungan manual.

Mempercepat proses pencarian dan pelaporan data.

Data tersimpan aman dan dapat diakses kapan saja.

5. Ruang Lingkup Proyek

Sistem mencatat data produk dan transaksi penjualan.

Sistem memungkinkan CRUD (Create, Read, Update, Delete) data produk dan penjualan.

Sistem menyediakan REST API untuk komunikasi antara frontend dan backend.

🛠️ Tech Stack
Layer	Teknologi
Frontend	React (Vite), JavaScript, Tailwind CSS
Backend	Node.js, Express.js (REST API)
Database	PostgreSQL
Package Manager	npm
Tools Tambahan	Sequelize / Prisma (opsional), Postman
✨ Fitur Utama

✅ CRUD Data Produk

✅ CRUD Data Penjualan

📅 Pencatatan transaksi harian

📊 Rekap penjualan (harian/bulanan) (opsional untuk pengembangan selanjutnya)

🧱 Arsitektur Sistem
Frontend (React + Tailwind)  →  REST API (Express)  →  PostgreSQL Database

🗂️ ERD (Entity Relationship Diagram)
┌───────────────┐           ┌────────────────────┐
│    Produk      │ 1       ∞ │     Penjualan       │
├───────────────┤           ├────────────────────┤
│ id (PK)        │◄─────────│ id (PK)             │
│ nama_produk    │          │ produk_id (FK)      │
│ harga_satuan   │          │ tanggal_penjualan   │
│ kategori       │          │ jumlah              │
└───────────────┘          │ total               │
                            └────────────────────┘

🔗 API Endpoint Documentation
Method	Endpoint	Deskripsi
Produk		
GET	/api/produk	Menampilkan seluruh produk
GET	/api/produk/:id	Menampilkan produk berdasarkan ID
POST	/api/produk	Menambahkan produk baru
PUT	/api/produk/:id	Mengubah data produk
DELETE	/api/produk/:id	Menghapus data produk
Penjualan		
GET	/api/penjualan	Menampilkan semua transaksi penjualan
POST	/api/penjualan	Menambahkan transaksi penjualan
PUT	/api/penjualan/:id	Mengubah data penjualan
DELETE	/api/penjualan/:id	Menghapus data penjualan
🚀 Setup Development
Prerequisites

Node.js 18+

npm

PostgreSQL

Frontend Installation
# Clone repository
git clone https://github.com/rubyabim/website-pencatatan-ibuiyos.git
cd website-pencatatan-ibuiyos

# Install dependencies
npm install

# Run development server
npm run dev

Backend Installation (Express + PostgreSQL)

Jika backend berada di folder terpisah, masuk ke folder backend (misal: /server)

cd server
npm install
npm run dev

📁 Struktur Proyek (Frontend)
website-pencatatan-ibuiyos/
├── src/
│   ├── components/          # Reusable components
│   ├── pages/               # Halaman utama
│   ├── services/            # API services
│   └── styles/              # Style & konfigurasi Tailwind
├── public/
├── package.json
└── tailwind.config.js

🌐 Environment Variables

Buat file .env pada backend:

DB_HOST=localhost
DB_USER=postgres
DB_PASSWORD=yourpassword
DB_NAME=penjualan_ibu_iyos
DB_PORT=5432

📦 Deployment

Aplikasi frontend dapat di-deploy pada:

Vercel

Netlify

Render

Backend dapat di-deploy pada:

Render

Railway

VPS
