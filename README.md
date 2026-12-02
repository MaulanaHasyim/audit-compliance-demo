# Audit Compliance — Demo Prototype

Demo statis untuk review desain alur **Dashboard → Audit Officer → CAPA**. Seluruh isi halaman adalah satu file `index.html`; tidak perlu build, server, atau login.

> **Data fiktif.** Semua nama hub, orang, temuan, dan skor di demo ini sudah disanitasi. Jangan mengganti data di folder ini dengan data hub, roster, email, atau skor asli.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Seluruh demo (HTML, CSS, JavaScript, data fiktif) |
| `.nojekyll` | Menonaktifkan pemrosesan Jekyll di GitHub Pages |
| `README.md` | Panduan ini |

## Publikasi ke GitHub Pages

### Cara 1 — lewat browser

1. Buat repository **public** baru di akun pribadi, misalnya `audit-compliance-demo`.
2. Buka repository → **Add file → Upload files**.
3. Drag semua isi folder `github-pages` (`index.html`, `.nojekyll`, `README.md`) ke halaman upload, lalu **Commit changes**.
4. Buka **Settings → Pages**.
5. Di **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main`, folder `/ (root)`, lalu **Save**.
7. Tunggu 1–2 menit. URL demo:

   ```text
   https://<username>.github.io/audit-compliance-demo/
   ```

   Untuk repository bernama `<username>.github.io`, URL-nya menjadi `https://<username>.github.io/`.

### Cara 2 — lewat terminal

Login sekali dengan akun GitHub pribadi:

```powershell
gh auth login
```

Lalu dari folder ini:

```powershell
cd "C:\Users\Maulana Hasyim\Documents\Default Project\github-pages"
git init -b main

# Jangan memakai email kantor di repo publik.
# Ambil alamat noreply dari GitHub → Settings → Emails.
git config user.name "<username-github>"
git config user.email "<id>+<username>@users.noreply.github.com"

git add .
git commit -m "Add sanitized Audit Compliance demo"
gh repo create audit-compliance-demo --public --source=. --remote=origin --push
```

Setelah push, aktifkan Pages lewat **Settings → Pages** seperti langkah 4–7 di atas.

> Jangan commit dengan email kantor. Jika `git config user.email` masih memakai email kerja, ganti dulu ke alamat noreply GitHub. Cara paling aman adalah upload lewat browser (Cara 1), karena commit akan memakai identitas akun GitHub dan email privat tidak ikut terekspos.

## Catatan penting

- GitHub Pages hanya menyajikan file statis. Login Google Workspace `@astronauts.id` **tidak** berjalan di sini.
- Situs Pages bersifat publik. Siapa pun yang memiliki tautan dapat membukanya, bahkan jika repository-nya private (kecuali GitHub Enterprise dengan access control).
- Demo ini tidak menyimpan data dan tidak terhubung ke Google Sheets, Drive, database, atau storage.
- Untuk demo internal dengan data asli, gunakan deployment internal/OAuth, bukan folder ini.
