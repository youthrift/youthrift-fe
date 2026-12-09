# AGENTS.md — COMITHRIFT Frontend (`proyek3`)

Dibaca otomatis oleh Antigravity di setiap sesi dan task pada workspace `proyek3`.

## 1. Urutan Baca Sebelum Mulai Task
- Periksa dan ikuti `AGENTS.md` serta `.agents/rules/*.md` di workspace aktif (jika ada) sebelum menganalisis atau mengubah kode.
- Jika task melibatkan integrasi API backend, periksa kontrak endpoint dan konvensi di repo `be-comithrift` (misalnya `cmd/api/main.go`, `internal/handlers/`, dan `PROGRESS.md`).

## 2. Aturan Git & Usulan Commit (Non-Negotiable)
- **Antigravity tidak pernah menjalankan `git add`, `git commit`, atau `git push` sendiri.** User yang menjalankan perintah git secara manual dari terminal.
- **Selalu sertakan saran pesan commit di akhir setiap task yang mengubah atau menambah file**, tanpa perlu diminta ulang.
- Gunakan format *Conventional Commits* berbahasa Indonesia yang ringkas dan jelas:
  `<tipe>(<lingkup>): <ringkasan singkat>` (tipe: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`), disertai daftar file terkait untuk di-stage.
