# Panduan Kontribusi

Terima kasih atas minatmu berkontribusi di ekosistem **Massbim Dev (imofakot)**.

## Alur Kerja Git & Pull Request

1. Buat branch baru dari main dengan penamaan yang jelas:
   - eat/<deskripsi-singkat> untuk fitur baru.
   - ix/<deskripsi-singkat> untuk perbaikan bug.
   - ci/<deskripsi-singkat> untuk perubahan workflow CI/CD.
   - docs/<deskripsi-singkat> untuk dokumentasi.
2. Gunakan commit yang ditandatangani (git commit -S) dengan pesan konvensional.
3. Buka Pull Request ke main dan pastikan seluruh pemeriksaan CI hijau sebelum di-merge.

## Aturan Merge

- PR dengan **1 commit**: gunakan **Squash and merge**.
- PR dengan **> 1 commit**: gunakan **Create a merge commit**.

## Catatan Penting

- Jangan menaikkan versi rilis (ersion.properties atau ersion root) pada PR biasa kecuali memang tugas rilis.
- Jangan pernah menyertakan token, PAT, atau keystore di dalam repositori.
