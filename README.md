# Backend Challenge

Project ini dibuat pakai framework NestJS dan TypeScript untuk menyelesaikan tes backend.

## Pemenuhan Syarat

- **Minimal 2 CRUD yang saling berkaitan**
Ada modul Users dan Posts. Relasinya one-to-many, jadi user bisa punya banyak post.

- **Menyimpan data pakai database SQL**
Database yang dipakai adalah SQLite (lewat better-sqlite3) dan TypeORM. File databasenya otomatis terbuat dengan nama database.sqlite waktu server jalan.

- **Authentication API pakai JWT token**
Fitur login dan register udah pakai JWT. Endpoint buat bikin post atau ubah data dijaga pakai JwtAuthGuard, jadi harus kirim Bearer Token.

- **Fitur e2e testing buat test token API**
Udah ada file testing e2e di folder test/auth.e2e-spec.ts. Test ini ngecek jalannya register, login dapet token, dan akses endpoint pakai token.

## Pattern Project

Pattern yang dipakai yaitu Modular Pattern dan Controller-Service-Repository bawaan NestJS.

Alasannya:
- Kodenya rapi dan gampang dicari karena dipisah per modul (Auth, Users, Posts).
- Pemisahan tugasnya jelas. Controller ngurus rute, Service ngurus logic, dan Repository ngurus query ke database.
- Gampang dimengerti programmer lain karena ini memang standar bawaan dari framework NestJS.

## Cara Menjalankan

Install dependencies:
```bash
npm install
```

Jalanin server:
```bash
npm run start:dev
```

Jalanin e2e test:
```bash
npm run test:e2e
```
