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

## 6. Lampiran Cuplikan Kode Utama (Minggu 10)

### `app/services/grade_service.py` ([Lihat kode lengkap di GitHub (210 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/app/services/grade_service.py))

````python
from decimal import Decimal
from typing import Optional

from sqlalchemy import select
from sqlalchemy.orm import Session

from app.exceptions import (
    CourseNotFoundError,
    GradeNotFoundError,
    InsufficientAttendanceError,
    InvalidGradeValueError,
    MahasiswaNotFoundError,
)
from app.models.grade import Grade, GradeHistory
from app.models.krs import KRS, KRSDetail, MataKuliah
from app.models.mahasiswa import Mahasiswa
from app.services.gpa_calculator import konversi_huruf_ke_angka

MIN_ATTENDANCE_PERCENT = Decimal("75.00")


class GradeService:
    """Service layer untuk manajemen nilai & audit trail (Minggu 9-10).

    Menegakkan:
    - Konversi nilai huruf -> angka secara deterministik (`Decimal`).
    - Business Rule presensi minimal 75% (nilai tidak boleh diinput jika < 75%).
    - Audit Trail otomatis ke tabel `grade_history` setiap kali nilai berubah
      dalam satu transaksi atomik.
    - Sinkronisasi ke kolom `krs_detail.nilai` jika baris KRS semester terkait ada.
    """

    def __init__(self, session: Session) -> None:
        self._session = session

    def _validate_attendance(self, presensi_persen: Decimal) -> Decimal:
        pct = Decimal(str(presensi_persen))
        if pct < Decimal("0") or pct > Decimal("100"):
            raise InvalidGradeValueError("Persentase presensi harus berada di antara 0% sampai 100%.")
        if pct < MIN_ATTENDANCE_PERCENT:
            raise InsufficientAttendanceError(
                f"Nilai tidak dapat diinput karena presensi mahasiswa ({pct:.2f}%) "
                f"kurang dari batas minimal {MIN_ATTENDANCE_PERCENT:.0f}%."
            )
        return pct

    def _parse_grade_letter(self, nilai_huruf: str) -> tuple[str, Decimal]:
        normalized = nilai_huruf.strip().upper()
        try:
            angka = konversi_huruf_ke_angka(normalized)
        except ValueError as exc:
            raise InvalidGradeValueError(str(exc)) from exc
        return normalized, angka

    def _sync_krs_detail(self, nim: str, kode_mk: str, semester: str, nilai_huruf: str) -> None:
# ... (dipotong untuk ringkasan laporan; total 210 baris — lihat lengkap di GitHub)
````
### `app/services/gpa_calculator.py` ([Lihat kode lengkap di GitHub (270 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/app/services/gpa_calculator.py))

````python
from collections import defaultdict
from collections.abc import Sequence
from dataclasses import dataclass
from decimal import Decimal, ROUND_HALF_UP

from sqlalchemy import select
from sqlalchemy.orm import Session

from app.exceptions import MahasiswaNotFoundError
from app.models.grade import Grade
from app.models.krs import DEFAULT_SKALA_NILAI
from app.models.mahasiswa import Mahasiswa

TWO_PLACES = Decimal("0.01")
ZERO_GPA = Decimal("0.00")

# Huruf nilai yang dinyatakan LULUS (nilai >= D sesuai Step 1 spesifikasi)
PASSING_GRADE_LETTERS: frozenset[str] = frozenset(
    {"A", "A-", "B+", "B", "B-", "C+", "C", "D"}
)


@dataclass(frozen=True)
class GradeRecord:
    """Representasi ringan satu baris nilai untuk perhitungan GPA murni tanpa DB."""

    kode_mk: str
    nama_mk: str
    sks: int
    semester: str
    nilai_huruf: str
    nilai_angka: Decimal


@dataclass(frozen=True)
class TranscriptCourseItem:
    kode_mk: str
    nama_mk: str
    sks: int
    nilai_huruf: str
    nilai_angka: Decimal
    mutu: Decimal
    is_lulus: bool


@dataclass(frozen=True)
class TranscriptSemesterBlock:
    semester: str
    semester_label: str
    courses: list[TranscriptCourseItem]
    total_sks: int
    total_mutu: Decimal
    ips: Decimal


# ... (dipotong untuk ringkasan laporan; total 270 baris — lihat lengkap di GitHub)
````
### `app/routers/grades.py` ([Lihat kode lengkap di GitHub (235 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-10/blob/main/app/routers/grades.py))

````python
from typing import Optional

from fastapi import APIRouter, Depends, Query, Response, status
from fastapi.responses import HTMLResponse
from sqlalchemy import select
from sqlalchemy.orm import Session

from app.database import get_db
from app.models.grade import Grade
from app.models.krs import MataKuliah
from app.models.mahasiswa import Mahasiswa
from app.schemas.grade import (
    GradeHistoryOut,
    GradeInput,
    GradeMutationResponse,
    GradeOut,
    GradeReferenceDataResponse,
    GradeUpdateInput,
    TranscriptCourseOut,
    TranscriptResponse,
    TranscriptSemesterOut,
)
from app.services.gpa_calculator import (
    calculate_ipk,
    calculate_ips,
    get_transcript,
    tentukan_predikat,
)
from app.services.grade_service import GradeService
from app.services.transcript_html import (
    export_transcript_to_csv,
    render_transcript_html,
)
from app.services.transcript_pdf import generate_transcript_pdf

router = APIRouter(tags=["Grades & Transcripts (Minggu 9-10)"])


def get_grade_service(db: Session = Depends(get_db)) -> GradeService:
    return GradeService(session=db)


def _to_grade_out(g: Grade) -> GradeOut:
    return GradeOut(
        id=g.id,
        nim=g.nim,
        kode_mk=g.kode_mk,
        nama_mk=g.mata_kuliah.nama if g.mata_kuliah else g.kode_mk,
        sks=g.mata_kuliah.sks if g.mata_kuliah else 0,
        semester=g.semester,
# ... (dipotong untuk ringkasan laporan; total 235 baris — lihat lengkap di GitHub)
````
