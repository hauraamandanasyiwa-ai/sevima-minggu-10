# Laporan Pembuatan Sistem — Minggu 10

## Finalisasi & Acceptance Test End-to-End (E2E) Lintas Modul SEVIMA-Mini

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Pengujian Integrasi & Acceptance Test E2E — Minggu 10  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 10:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-10  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-10.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-10/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-10.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Tahap finalisasi dan verifikasi terpadu lintas modul SEVIMA-Mini melalui penyusunan Acceptance Test End-to-End (E2E). Memastikan seluruh alur bisnis dari pengisian & persetujuan KRS, penjadwalan & notifikasi perubahan jadwal, penginputan nilai & audit trail, perhitungan IPS/IPK, hingga pencetakan transkrip berjalan mulus secara menyeluruh.

## 2. Komponen & Fitur Utama yang Dibangun

- Skenario Acceptance Test End-to-End (E2E) yang menghubungkan seluruh siklus hidup mahasiswa lintas modul KRS, Jadwal & Notifikasi, Nilai & Audit Trail, GPA, dan Transkrip.
- Verifikasi konsistensi data lintas transaksi antara KRSManager, SchedulingService, OutboxDispatcher, GradeService, dan GPACalculator.
- Pengujian regresi penuh terhadap seluruh endpoint REST API (KRS, Jadwal, Conflict Resolver, Nilai, dan Transkrip PDF/HTML/CSV).
- Validasi output dokumen akhir transkrip (PDF ReportLab, HTML resmi, dan CSV) terhadap data nilai yang telah mengalami perubahan dan tercatat di audit trail.
- Penyusunan laporan hasil pengujian End-to-End sebagai jaminan kualitas sebelum penambahan modul keuangan.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/services/gpa_calculator.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/app/services/gpa_calculator.py) | Mesin perhitungan IPS/IPK terintegrasi dengan modul KRS |
| [`app/services/grade_service.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/app/services/grade_service.py) | Layanan nilai dan pencatatan riwayat audit |
| [`app/services/scheduling_service.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/app/services/scheduling_service.py) | Layanan penjadwalan terintegrasi dengan invalidasi KRS |
| [`app/services/krs_manager.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/app/services/krs_manager.py) | Manajemen KRS lintas alur E2E |
| [`README.md`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/README.md) | Panduan menjalankan seluruh test suite & demo portal |

## 4. Pengujian, Validasi & Cara Menjalankan

Seluruh acceptance test End-to-End lintas modul dan test suite regresi (Minggu 5–10) lulus 100% tanpa regresi.

```bash
python -m pytest -v
```

## 5. Riwayat Commit GitHub (Minggu 10)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`4c09cb6`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/commit/4c09cb6) | 2026-11-22 | feat(e2e): finalisasi Minggu 10 (Acceptance Test End-to-End lintas modul KRS, Jadwal & Notifikasi, Nilai & Audit Trail, GPA, Transkrip PDF/HTML/CSV & laporan E2E) |
| [`2e9359d`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/commit/2e9359d) | 2026-11-22 | feat(grades): implementasi Minggu 9-10 Modul Nilai & Transkrip (Grade Management, GPA Calculator IPS/IPK, Audit Trail grade_history, PDF ReportLab + HTML + CSV, Portal Web Dosen, 12+ IPK tests) |
| [`2a4f2c8`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/commit/2a4f2c8) | 2026-11-22 | feat(schedule): implementasi Minggu 8 (Observer + Outbox, 3 kanal log, integrasi KRS system->revision, AI Rescheduler 4-stage, Conflict Resolver UI, iCalendar .ics, UML sequence diagram) |
| [`2390dbe`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/commit/2390dbe) | 2026-11-20 | feat(schedule): implementasi modul Jadwal & Ruang Minggu 7 (model, detektor 3D naive+sweep, SchedulingService, capacity check, tests, docs) |
