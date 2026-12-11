STUDY MATRIX - DEPLOY VERCEL

1. Extract ZIP.
2. Upload semua kandungan folder ini ke GitHub repository.
3. Import repository ke Vercel.
4. Settings > Build and Development Settings: Framework Preset = Other; Build Command kosong/OFF; Output Directory = .; Install Command kosong/OFF.
5. Deploy.

Laman kuiz: /
Dashboard: /admin

IMPORT KUIZ: Di /admin muat naik fail JSON. Format contoh boleh dimuat turun dari dashboard. Jawapan: A=0, B=1, C=2, D=3. Import disimpan dalam localStorage peranti itu sahaja. Untuk mengedarkan kuiz baharu kepada semua pengguna, perlukan pangkalan data atau deploy fail set kuiz baharu.


PENTING - LALUAN ADMIN
Fail vercel.json telah ditambah supaya /admin dan /admin/ memaparkan admin/index.html.
Pastikan vercel.json, index.html dan folder admin berada di ROOT repository yang sama.
Jangan upload ZIP sebagai satu fail ke Vercel; extract dahulu dan upload kandungannya.
