# PENTAX — Ruang Belajar Ekonomi
Website statis Pentax untuk GitHub Pages.

## Publikasi
Repository Settings → Pages → Build and deployment → Source: **GitHub Actions**.
Workflow `.github/workflows/pages.yml` akan menerbitkan situs setiap ada push ke `main`.

## Catatan tutor AI
GitHub Pages hanya melayani file statis. Tutor lokal dari materi yang tertanam di halaman tetap bisa dipakai, tetapi endpoint `/api/chat` dan panel admin memerlukan backend Node.js terpisah. Jangan pernah menaruh API key di HTML/JavaScript publik.
