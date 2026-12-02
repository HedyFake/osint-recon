---
name: osint-recon
description: Open-Source Intelligence (OSINT) workflow untuk pencarian username, email, domain, nomor HP, dan profil publik. verifikasi identitas publik, CTF, riset akademik). Semua tool yang dipakai bersifat open-source dan memproses data publik.
version: 1.0.0
author: xhedy_fake
license: MIT
target_os: [linux, debian, ubuntu, macos]
---

# OSINT Recon Skill
## Kapan Skill Ini Aktif

Trigger ketika user meminta:
- "cari username X di banyak platform"
- "cek email ini terdaftar di mana"
- "OSINT nama <X> / nomor <Y> / domain <Z>"
- "recon target <username|email|domain>"
- berikan deskripsi atau berita text mengenai x di platform yang ada
- jika ada gambar dari si x tolong unduh dan tampilkan dalam terminal kitty  ```contoh: https://www.google.com/search?sa=X&sca_esv=ccb58f222acbbe89&sxsrf=AKL5yDi19o8aG4P5ynJMNr-S1zC2hvuGtg:1796182756239&udm=2&fbs=ACAhTvw6mP8FTfVB4ojdPHcdX-lJffkxlSUzCFc904ZIfc_sqEPXKwSSgeNjarM5fZ-fPp8Yw4lHlgo9KyGwe-5k9w5OcZjSoeW5xq6_TeIObLk9O4ERtSnA6-vc7ArLDtEnuqkB6BjVeWm1kJvBzNcj5JtFJILg0qccOG1HVwZ2cLjkf7qGpWY-Ynz1XIuzcHXFHanxLCIpfu9xNyhHWH2IAntznM4vHQ&q={X}&ved=2ahUKEwioi4yZ5rOYAxVIzzgGHe9XEzgQtKgLegQIFhAB&biw=1344&bih=596&dpr=1 ``` parameter{x} sebagai terget

## Workflow Utama
[1] Scope & Auth → [2] Wide Recon → [3] Deep Recon → [4] Correlate → [5] Report

### Step 1 — Wide Recon (domain/email)
Jalankan **theHarvester** + **spiderfoot** untuk pemetaan luas:
```bash
theHarvester -d {domain} -b google,bing,duckduckgo,crtsh -l 500 -f harvest_{domain}
spiderfoot -s {domain} -o tab -q
```
### Step 2 — Username Enumeration
```bash
sherlock {username} --output sherlock_{username}.txt
maigret {username} --html --pdf -J out_{username}.json
```

Gunakan scripts/profile_scraper.py untuk ambil bio dari platform yang ada di references/PLATFORMS.md.

### Step 3 — Email Investigation
bash
holehe {email}              # cek registrasi di situs mana
ghunt email {email}         # Google account footprint
Catatan: GHunt butuh cookie Google yang valid dan hanya untuk akun yang Anda punya akses.

### Step 4 — Phone Investigation
``` bash
python gtc_ui.py            # getcontact-ext (UI)
```

### Step 5 — Correlation & Report
Gabungkan hasil ke JSON lalu render ke template biodata:

``` bash
python scripts/merge_report.py --inputs out_*.json --template templates/biodata_template.txt --out REPORT.md
```
Step 6 — Image Handling (opsional)
bash
bash scripts/image_fetch.sh {profile_image_url}
# menampilkan: kitty +kitten icat cache/{hash}.jpg

