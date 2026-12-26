# Kuis Pintar Kelas 2

Aplikasi Android berisi kuis pilihan ganda untuk siswa SD/MI kelas 2.

## Fitur

- 540 soal dari 9 pelajaran (3 bab per pelajaran, 20 soal per bab)
- 10 atau 20 soal per kuis, urutan diacak
- Soal bisa dibacakan dengan suara
- Jawaban langsung dinilai, yang salah bisa diulang
- Tambah, edit, dan hapus soal
- Export dan import soal (JSON)

## Mata Pelajaran

Matematika, Bahasa Indonesia, Bahasa Inggris, Aqidah Akhlak, Fiqih, Qur'an Hadits, BTQ, Bahasa Arab, Sejarah Islam

## Cara Pakai

1. Atur jumlah soal di halaman utama.
2. Pilih pelajaran dan bab.
3. Ketuk jawaban, lalu **Lanjut**.

Untuk suara, pasang data suara Indonesia, Inggris, dan Arab di pengaturan Text-to-speech HP.

## Kelola Soal

Buka **Tambah / Edit Soal**. Export soal sebelum uninstall agar perubahan tidak hilang.

Format import:

```json
{
  "questions": [
    {
      "id": "mtk_1_baru1",
      "subjectId": "mtk",
      "chapterId": "mtk_1",
      "q": "5 + 3 = ...",
      "options": ["6", "7", "8", "9"],
      "answer": 2
    }
  ]
}
```

`answer`: 0 = A, 1 = B, 2 = C, 3 = D.

## Build APK

**GitHub Actions:** buka tab **Actions > Build APK**, lalu unduh **KuisPintar-apk** dari bagian Artifacts.

**Android Studio:** ekstrak `KuisPintar.zip`, buka foldernya, lalu pilih **Build > Build APK(s)**. Butuh JDK 17, Android SDK 34, dan Gradle 8.7 atau lebih baru.

## Info

- Package: `id.kuispintar.sd`
- Versi: 2.0
- Minimum: Android 7.0
