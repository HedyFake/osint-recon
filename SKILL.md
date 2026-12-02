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
- ambil data dari facebook mulai dari tanggal postingan bio data secara lengkap```https://www.google.com/search?q=facebook+hedy+fake&oq=facebook+{x}&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIHCAEQIRigAdIBCDU4NjJqMGo0qAIAsAIB&sourceid=chrome&source=chrome.ob&ie=UTF-8 ``` parameter{x} sebagai terget
- ambil data dari instagram secara lengkap nama postingan dan lain lain ```https://www.google.com/search?q=instagram+{x}&oq=facebook+{x}&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIHCAEQIRigAdIBCDU4NjJqMGo0qAIAsAIB&sourceid=chrome&source=chrome.ob&ie=UTF-8 ``` parameter{x} sebagai terget
- ambil scribd data unduh filnya dan bancakan secara lengkap tentang user ```https://www.google.com/search?q=scripd+m+hedy+wibianto&sca_esv=ccb58f222acbbe89&sxsrf=AKL5yDhf0QnDPHo6pLzDd1xtTmVVuaTUOQ%3A1796184393603&ei=SZkPa7iiJI2Ug8UP8-2xqQE&uact=5&oq=scripd+{x}&gs_lp=Egxnd3Mtd2l6LXNlcnAiFnNjcmlwZCBtIGhlZHkgd2liaWFudG8yBxAhGAoYoAEyBxAhGAoYoAFIvlFQAFj9TnAAeACQAQCYAYgCoAGAGKoBBjYuMTEuNbgBA8gBAPgBAZgCF6AC_SvCAgQQIxgnwgILEAAYgAQYsQMYgwHCAggQABiABBixA8ICERAuGIAEGLEDGIMBGMcBGNEDwgIFEAAYgATCAgoQABiABBiKBRhDwgINEAAYgAQYigUYQxixA8ICCBAAGIAEGMsBwgIVEC4YgAQYChgLGLEDGIMBGMcBGNEDwgIJEAAYgAQYChgLwgIMEAAYgAQYChgLGLEDwgIQEAAYgAQYigUYChixAxiDAcICJBAuGIAEGAoYCxixAxiDARjHARjRAxiXBRjcBBjeBBjgBNgBAcICDxAAGIAEGAoYCxixAxiDAcICDxAuGIAEGAoYCxjHARjRA8ICCRAAGIAEGA0YE8ICCBAAGB4YDRgTwgIGEAAYHhgNwgIIEAAYBRgeGA3CAggQABgIGB4YDcICChAAGAgYHhgNGArCAgUQABjvBcICCBAAGIAEGKIEmAMAugYGCAEQARgUkgcKMC4xNy41LjctMaAH4oUBsgcGMC4xNy41uAeaHcIHCDItMi4xMi45yAeqA4AIAQ&sclient=gws-wiz-serp```   parameter{x} sebagai target      persing semua menggunakan BeautifulSoup4 ambil data diri secara lengkap dan unduh file bila ada data target 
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

# 🛰️ AI Geolocation — Tools, Workflow & Google Maps Verification

> Sub-modul dari skill `osint-recon` untuk menebak lokasi dari foto
> menggunakan AI, lalu **memverifikasi** hasilnya di Google Maps /
> Google Earth / Street View.
>
> **Kategori:** Images / Geolocation / Metadata / Verification
> **Risiko legal:** Sedang (lihat §7) · **Akurasi:** Variabel (lihat §6)

---

## 📑 Daftar Isi

1. [Kapan modul ini dipakai](#1-kapan-modul-ini-dipakai)
2. [Peta tool AI geolokasi](#2-peta-tool-ai-geolokasi)
3. [Tabel perbandingan fitur](#3-tabel-perbandingan-fitur)
4. [Integrasi CLI / script plugin](#4-integrasi-cli--script-plugin)
5. [Workflow end-to-end](#5-workflow-end-to-end)
6. [Akurasi & benchmark](#6-akurasi--benchmark)
7. [Catatan legal & etika](#7-catatan-legal--etika)
8. [Cheat sheet Google Maps / Earth](#8-cheat-sheet-google-maps--earth)

---

## 1. Kapan modul ini dipakai

Aktif ketika user meminta:

- "cari lokasi foto ini"
- "di mana foto ini diambil?"
- "geolocate image / gambar / video frame"
- "cocokkan foto dengan Google Maps"
- "AI bisa nebak lokasi foto?"

**Prasyarat:** foto sudah punya dugaan awal (dari caption, konteks, atau
petunjuk visual). AI **bukan pengganti verifikasi manual**.

---

## 2. Peta tool AI geolokasi

### 2.1 Diagram alur tool
┌─────────────────────────────┐
│ INPUT: foto / frame video │
└──────────────┬──────────────┘
│
┌──────────────▼──────────────┐
│ STEP 0 — Cek EXIF metadata │
│ exiftool -GPS* -time │
└──────────────┬──────────────┘
│ GPS ada? → selesai (akurat 100%)
│ GPS hilang / stripp ed
┌──────────────▼──────────────┐
│ STEP 1 — AI Prediction Layer│
└──────────────┬──────────────┘
│
┌───────────────┬───────────┼───────────┬───────────────┐
▼ ▼ ▼ ▼ ▼
┌─────────┐ ┌──────────┐ ┌─────────┐ ┌─────────┐ ┌──────────┐
│ Picarta │ │ GeoSpy │ │GeoSeer │ │GeoIntel│ │ Photo │
│ (web) │ │ (web) │ │(web) │ │(OSS) │ │ Location │
└────┬────┘ └────┬─────┘ └────┬────┘ └────┬────┘ │ (Apify) │
│ │ │ │ └────┬─────┘
└──────────────┴────────────┴───────────┴─────────────┘
│
┌──────────────▼──────────────┐
│ STEP 2 — Kandidat lokasi │
│ + confidence + googleMapsUrl│
└──────────────┬──────────────┘
│
┌──────────────▼──────────────┐
│ STEP 3 — VERIFIKASI MANUAL │
│ Google Maps / Earth / SV │
│ (bandingkan visual) │
└──────────────┬──────────────┘
│
┌──────────────▼──────────────┐
│ STEP 4 — Report + confidence │
│ merge_report.py → REPORT.md │
└─────────────────────────────┘

text

### 2.2 Katalog tool per tipe

#### 🟢 Web-based (tanpa instalasi)

| Tool | URL | Input | Output | Free tier | Best for |
|------|-----|-------|--------|-----------|----------|
| **Picarta** | https://picarta.ai/ | JPG/PNG | GPS + kota + negara + confidence + peta | 1 pencarian | Street-level photo, tanpa EXIF |
| **GeoSpy** | https://geospy.ai/ | JPG | Area geografis + analisis visual | License $39 lifetime | Second opinion terstruktur |
| **GeoSeer** | https://geoseer.ai/ | JPG | 8 kandidat + koordinat + reasoning + link GMaps | Mulai $19/bln | Kasus kompleks multi-agent |
| **Photo Location Finder** | https://apify.com/ (cari "photo-location-finder") | Batch 10 gambar | Nama lokasi, koordinat, confidence, landmark, `googleMapsUrl` | Pay-per-run | Batch processing via API |

#### 🔵 Open-source / self-host

| Tool | Install | Model | Output | Butuh API key? |
|------|---------|-------|--------|----------------|
| **GeoIntel** | `git clone <repo>` + `pip install -r requirements.txt` | Google Gemini (vision) | Koordinat + link GMaps | ✅ Gemini API |
| **GeoFinder (Chrome Ext)** | Chrome Web Store | Gemini vision | Link GMaps per image | ✅ Gemini API key |
| **GeoSpy-Docker** (varian komunitas) | `docker pull` dari registry komunitas | Model lokal / GeoCLIP | Lat/lon + top-K | ❌ |
| **GeoCLIP** | `pip install geoclip` | Contrastive learning (paper 2023) | Top-K GPS + confidence | ❌ |
| **Img2Loc (Microsoft)** | GitHub | Dense captioning + retrieval | Kandidat lokasi + penalaran | ❌ |

#### 🟡 Video / batch

| Tool | Tipe | Catatan |
|------|------|---------|
| **InVID / WeVerify** | Browser ext | Extract keyframe → cari manual di tool di atas |
| **FFmpeg + Picarta loop** | Script | Ekstrak frame tiap 5 detik → batch ke Picarta/Photo Location Finder |
| **Apify "Photo Location Finder"** | API | Handle 10 gambar sekaligus, output JSON siap merge |

---

## 3. Tabel perbandingan fitur

| Fitur | Picarta | GeoSpy | GeoSeer | GeoIntel (OSS) | Photo Location Finder |
|-------|---------|--------|---------|----------------|------------------------|
| **Harga** | Free (1x) / paid | $39 lifetime | $19+/bln | Gratis (bayar Gemini) | Pay-per-run |
| **Confidence score** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Link Google Maps** | ✅ (peta) | ❌ (butuh copy coord) | ✅ | ✅ langsung | ✅ (`googleMapsUrl`) |
| **Reasoning visual** | Terbatas | ✅ | ✅ detail | ✅ | ✅ |
| **Batch / API** | 💰 API | ❌ | ✅ | ✅ | ✅ |
| **Self-host** | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Offline** | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Bahasa output** | Multi | EN | EN | Configurable | EN |
| **Khusus face landmark** | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Kombinasi dengan reverse image** | Manual | Manual | ✅ built-in | Manual | Manual |

---

## 4. Integrasi CLI / script plugin

### 4.1 Skrip `scripts/geolocate.py`

Skrip bantu untuk mengekstrak EXIF terlebih dahulu, lalu memanggil
tool AI via API (jika tersedia), dan menormalkan hasil ke skema plugin.

```python
#!/usr/bin/env python3
"""
geolocate.py — Analisis lokasi dari foto.

Step 0: extract EXIF (exiftool)
Step 1: call AI provider (picarta / geospy / geointel / apify)
Step 2: normalize → {candidates:[{lat,lon,confidence,google_maps_url,...}]}
Step 3: emit JSON for merge_report.py
"""
import json, subprocess, argparse, sys, os, pathlib, requests

def extract_exif(path):
    try:
        r = subprocess.run(
            ["exiftool", "-json", "-GPSLatitude", "-GPSLongitude",
             "-GPSPosition", "-DateTimeOriginal", "-Model", "-Make",
             "-LensModel", "-Software", path],
            capture_output=True, text=True, timeout=30,
        )
        data = json.loads(r.stdout or "[]")
        return data[0] if data else {}
    except (FileNotFoundError, json.JSONDecodeError) as e:
        print(f"[!] exiftool gagal: {e}", file=sys.stderr)
        return {}

def picarta_predict(path, api_key=None):
    api_key = api_key or os.getenv("PICARTA_API_KEY")
    if not api_key:
        return {"error": "PICARTA_API_KEY belum diset"}
    with open(path, "rb") as f:
        r = requests.post(
            "https://picarta.ai/api/v1/geo",
            headers={"Authorization": f"Bearer {api_key}"},
            files={"image": f}, timeout=60,
        )
    if r.status_code != 200:
        return {"error": f"HTTP {r.status_code}: {r.text[:200]}"}
    d = r.json()
    return {
        "provider": "picarta",
        "lat": d.get("latitude"), "lon": d.get("longitude"),
        "city": d.get("city"), "country": d.get("country"),
        "confidence": d.get("confidence"),
        "google_maps_url":
            f"https://www.google.com/maps?q={d.get('latitude')},{d.get('longitude')}",
        "raw": d,
    }

def apify_photo_location(path, token=None):
    token = token or os.getenv("APIFY_TOKEN")
    if not token:
        return {"error": "APIFY_TOKEN belum diset"}
    # Upload image as base64 ke actor (contoh endpoint generik)
    import base64
    b64 = base64.b64encode(pathlib.Path(path).read_bytes()).decode()
    r = requests.post(
        "https://api.apify.com/v2/acts/photo-location-finder/run-sync-get-dataset-items",
        params={"token": token},
        json={"imageBase64": b64}, timeout=120,
    )
    if r.status_code != 200:
        return {"error": f"HTTP {r.status_code}: {r.text[:200]}"}
    items = r.json()
    if not items:
        return {"error": "no items returned"}
    it = items[0]
    return {
        "provider": "apify_photo_location_finder",
        "lat": it.get("latitude"), "lon": it.get("longitude"),
        "location_name": it.get("locationName"),
        "confidence": it.get("confidence"),
        "landmarks": it.get("landmarks", []),
        "google_maps_url": it.get("googleMapsUrl"),
        "raw": it,
    }

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("image")
    ap.add_argument("--provider", choices=["picarta", "apify", "none"],
                    default="none")
    ap.add_argument("-o", "--out", default="out_geo.json")
    args = ap.parse_args()

    report = {
        "image": args.image,
        "exif": extract_exif(args.image),
        "candidates": [],
    }

    if args.provider == "picarta":
        report["candidates"].append(picarta_predict(args.image))
    elif args.provider == "apify":
        report["candidates"].append(apify_photo_location(args.image))

    pathlib.Path(args.out).write_text(
        json.dumps(report, indent=2, ensure_ascii=False),
        encoding="utf-8",
    )
    print(f"[✓] {args.out}")

    if report["exif"].get("GPSPosition"):
        print(f"[★] EXIF GPS sudah ada: {report['exif']['GPSPosition']}")
        print("    → verifikasi langsung di Google Maps (lebih akurat dari AI)")

if __name__ == "__main__":
    main()
4.2 Penggunaan
bash
# Step 0 saja (gratis, akurat jika ada GPS)
python scripts/geolocate.py photo.jpg --provider none -o out_geo.json

# Dengan Picarta (butuh API key berbayar)
export PICARTA_API_KEY="xxxx"
python scripts/geolocate.py photo.jpg --provider picarta -o out_geo.json

# Dengan Apify Photo Location Finder
export APIFY_TOKEN="xxxx"
python scripts/geolocate.py photo.jpg --provider apify -o out_geo.json
4.3 Batch video → frame → geolocate
bash
#!/usr/bin/env bash
# video_geolocate.sh — extract frames + loop geolocate.py
set -euo pipefail
VIDEO="${1:?usage: video_geolocate.sh <video.mp4>}"
OUT="geo_${VIDEO%.*}"; mkdir -p "$OUT"

# 1. Ekstrak 1 frame tiap 5 detik
ffmpeg -i "$VIDEO" -vf "fps=1/5" -q:v 2 "$OUT/frame_%04d.jpg"

# 2. Loop
for f in "$OUT"/frame_*.jpg; do
  python scripts/geolocate.py "$f" --provider picarta \
    -o "${f%.jpg}.geo.json"
done

# 3. Gabungkan
python scripts/merge_report.py \
  --inputs "${OUT}/frame_*.geo.json" \
  --out "REPORT_${VIDEO%.*}.md"
4.4 Integrasi ke merge_report.py
geolocate.py menghasilkan skema yang kompatibel dengan merge_report.py
(kunci candidates[].lat/lon/confidence/google_maps_url). Field ini akan
otomatis muncul di tabel "📍 Geolokasi" pada REPORT_<target>.md.

Tambahkan blok berikut di scripts/merge_report.py (setelah fungsi render):

python
def render_geo(docs):
    rows = []
    for _, d in docs:
        for c in d.get("candidates", []):
            rows.append(
                f"| {c.get('provider','-')} | "
                f"{c.get('lat','?')}, {c.get('lon','?')} | "
                f"{c.get('confidence','-')} | "
                f"[Maps]({c.get('google_maps_url','-')}) |"
            )
    if not rows:
        return ""
    return "\n## 📍 Kandidat Geolokasi (AI)\n\n"
    "| Provider | Lat, Lon | Confidence | Google Maps |\n"
    "|----------|----------|------------|-------------|\n" + "\n".join(rows)
5. Workflow end-to-end
5.1 Flow utama (7 langkah)
#	Langkah	Tools	Output
0	Cek EXIF metadata	exiftool	GPS (jika ada → selesai)
1	Ekstrak petunjuk visual manual	mata + zoom	daftar clue (rambu, arsitektur, vegetasi, bahasa)
2	AI prediction	Picarta / GeoSpy / GeoSeer	top-k koordinat + confidence
3	Generate Google Maps URL	manual atau via skrip	google.com/maps?q=lat,lon
4	Buka Street View	Google Maps → Pegman	citra jalanan
5	Bandingkan visual 1:1	mata + screenshot	cocok / tidak cocok
6	Time Machine check	Google Earth historical imagery	kondisi masa lalu
7	Report + confidence	merge_report.py	REPORT_*.md
5.2 Contoh konkret — foto tanpa EXIF
bash
# 1. Cek metadata
exiftool photo.jpg | grep -Ei "gps|date|model|lens"
# → tidak ada GPS. Ada "Model: Canon EOS 90D", "Date: 2023-08-14"

# 2. Analisis visual manual
#   - Rambu jalan: "Jl. Malioboro" → Yogyakarta
#   - Vegetasi: pohon tanjung
#   - Arsitektur: kolonial Belanda + gapura Jawa
#   Hipotesis: Yogyakarta, area Malioboro / Kraton

# 3. AI prediction (Picarta)
python scripts/geolocate.py photo.jpg --provider picarta -o out_geo.json
# → lat=-7.7956, lon=110.3695, city=Yogyakarta, confidence=0.82
# → google_maps_url=https://www.google.com/maps?q=-7.7956,110.3695

# 4. Buka URL → Street View
#   - Cocokkan: bentuk gapura, warna paving, posisi PKL
#   - Time Machine (Google Earth): cek foto 2023 vs foto target

# 5. Report
python scripts/merge_report.py \
  --inputs out_geo.json \
  --out REPORT_photo_20260814.md
5.3 Decision tree — kapan AI vs manual
text
EXIF GPS ada? ── ya ──► verifikasi Street View → DONE (confidence: High)
       │
       tidak
       ▼
Petunjuk visual jelas? (rambu, landmark ikonik, bahasa)
       │
       ya ──► manual search di Google Maps dulu
       │       (AI bisa konfirmasi / second opinion)
       │
       tidak ──► AI prediction → verifikasi visual
                 │
                 ├─ confidence > 0.7 ──► Street View cross-check
                 ├─ confidence 0.4-0.7 ──► multi-tool consensus
                 └─ confidence < 0.4 ──► jangan report, cari clue lain
6. Akurasi & benchmark
6.1 Angka yang perlu diketahui
Sumber	Metrik	Angka
Benchmark 2026 (Picarta/GeoSpy komparatif)	Akurasi dalam radius 1 km	65,6 %
Benchmark yang sama	Akurasi video cross-platform	6,4 %
GeoCLIP paper (2023)	Recall@1 (top-1 city)	~ 40 %
Img2Loc (Microsoft, 2024)	City-level accuracy (subset)	~ 55 %
Picarta (vendor claim)	Top-1 country	~ 88 %
GeoSpy (vendor claim)	Median error	~ 25 km
6.2 Bias yang harus diwaspadai
Geografis: lebih akurat di NA/EU (banyak data latih), kurang di Asia Tenggara, Afrika, Amerika Selatan.

Tipe scene: landmark ikonik > street scene > indoor > alam tanpa ciri.

Waktu: model dilatih sampai cut-off tertentu → bangunan baru tidak dikenali.

Kualitas foto: blur, crop ekstrem, filter → akurasi turun drastis.

6.3 Interpretasi confidence
Confidence	Interpretasi	Aksi
> 0,85	sangat mungkin benar	tetap verifikasi Street View
0,6 – 0,85	mungkin benar	cek konsistensi visual (rambu, medan)
0,4 – 0,6	kandidat lemah	multi-tool consensus + clue manual
< 0,4	tidak bisa diandalkan	jangan report, cari clue lain
❗ Aturan: AI tidak pernah boleh jadi satu-satunya sumber dalam laporan
final. Setiap klaim lokasi wajib disertai bukti visual dari Google Maps /
Street View / Google Earth.



8. Cheat sheet Google Maps / Earth
8.1 URL langsung ke koordinat
text
https://www.google.com/maps?q=LAT,LON
https://www.google.com/maps/@LAT,LON,15z            # zoom 15
https://www.google.com/maps/@LAT,LON,15z/data=!3m1!1e3  # satelit
https://www.google.com/maps/@LAT,LON,3a,75y,0h,90t  # street view angle
8.2 Google Street View manual
Buka https://www.google.com/maps

Zoom ke area prediksi

Seret Pegman (ikon kuning) ke jalan biru

Bandingkan dengan foto target:

Bangunan — bentuk atap, jumlah jendela, warna cat

Tiang listrik / lampu — model, posisi

Rambu / papan nama — bahasa, font, warna

Vegetasi — jenis pohon, tinggi

Jalan — lebar, marka, material aspal

Perhatikan tanggal citra (pojok kiri bawah Street View)

8.3 Google Earth historical imagery
Buka Google Earth Pro (gratis) atau earth.google.com

Zoom ke lokasi

Klik ikon jam (Time Machine) di toolbar

Geser slider ke tahun yang diinginkan

Cocokkan dengan foto (mis. bangunan yang di foto sudah tidak ada)

8.4 Format koordinat
Format	Contoh	Dipakai oleh
Decimal	-7.7956, 110.3695	API, tool AI
DMS	7°47'44"S 110°22'10"E	EXIF, peta resmi
Plus Code	6P3J+PP Yogyakarta	Google Maps share
Geo URI	geo:-7.7956,110.3695	Android intent
Konversi DMS → Decimal:

text
decimal = degrees + minutes/60 + seconds/3600
(negatif jika S / W)
8.5 Trik Street View lanjutan
Sun position check — posisi matahari harus konsisten dengan jam di foto

Shadow direction — bandingkan bayangan objek di foto vs citra

License plate / sign blur — Google mem-blur rambu, tapi bentuk & warna masih bisa dicocokkan

Historical Street View — klik "See more dates" di pojok kiri atas

📎 Lampiran — Skema JSON output geolocate.py
json
{
  "image": "photo.jpg",
  "exif": {
    "Model": "Canon EOS 90D",
    "DateTimeOriginal": "2023:08:14 10:32:11",
    "GPSPosition": null
  },
  "candidates": [
    {
      "provider": "picarta",
      "lat": -7.7956,
      "lon": 110.3695,
      "city": "Yogyakarta",
      "country": "Indonesia",
      "confidence": 0.82,
      "google_maps_url": "https://www.google.com/maps?q=-7.7956,110.3695",
      "raw": { "...": "..." }
    }
  ]
}
Output ini otomatis dikonsumsi merge_report.py dan muncul di bagian
"📍 Kandidat Geolokasi (AI)" pada laporan final.

Versi 1.0 · Terakhir diperbarui: {{DATE}} · Bagian dari osint-recon skill

text

---

## 📌 Ringkasan pemetaan

| Bagian MD | Fungsi |
|-----------|--------|
| **§2 Peta tool** | Diagram alur + katalog 3 tipe (web, OSS, video) |
| **§3 Tabel perbandingan** | 9 fitur × 5 tool utama untuk pemilihan cepat |
| **§4 Skrip `geolocate.py`** | Integrasi langsung ke plugin `osint-recon` |
| **§5 Workflow 7 langkah** | Dari EXIF → AI → Street View → report |
| **§6 Akurasi** | Angka benchmark jujur + tabel interpretasi confidence |
| **§7 Legal** | Matriks risiko + mitigasi per regulasi |
| **§8 Cheat sheet** | URL Google Maps, Street View, Time Machine, format koordinat |

```
---


# Photo Geolocation (AI + Google Maps)

Skill ini memandu agent menentukan **di mana sebuah foto diambil** melalui empat langkah: ekstraksi metadata, membaca petunjuk visual, menghasilkan kandidat lokasi dengan AI, lalu **mencocokkannya secara visual di Google Maps / Street View** sampai ada minimal 3 fitur yang cocok.

> Prinsip utama: **AI hanya menghasilkan hipotesis, verifikasinya tetap visual.** Tebakan Picarta/GeoSpy/LLM tidak pernah dianggap jawaban akhir sebelum dicocokkan di peta.

---

## 0. Gerbang Etika (WAJIB sebelum mulai)

Tanyakan atau pastikan dulu **tujuan** dan **siapa yang ada di foto**.

| ✅ Boleh dikerjakan 
|---|---|
| Verifikasi foto/video berita, hoaks, konflik, bencana | Mencari rumah, alamat, sekolah, atau tempat kerja orang pribadi |
| Foto milik sendiri (mengecek kebocoran lokasi) | Melacak keberadaan pasangan/mantan/kenalan/akun anonim |
| Kasus orang hilang lewat jalur resmi (TraceLabs, polisi) | Foto anak di bawah umur dengan tujuan mencari lokasinya |
| Landmark, pemandangan, tempat umum, latihan GeoGuessr | Mengidentifikasi orang lewat wajah lalu memetakan lokasinya |
| Riset keamanan/OSINT yang sudah diberi izin | Permintaan yang tujuannya mendatangi/menemui seseorang tanpa persetujuannya |




---

## 1. Amankan Bukti

1. Simpan file asli. Jangan pakai screenshot jika file aslinya tersedia, karena kompresi ulang merusak metadata dan detail.
2. Hitung hash: `sha256sum foto.jpg`.
3. Catat sumber: URL, akun pengunggah, waktu unggah (yt-dlp/gallery-dl menyimpan JSON metadata-nya).

## 2. Metadata (Cara Tercepat)

```bash
exiftool -G -a -s foto.jpg                       # semua tag
exiftool -gpslatitude -gpslongitude -n foto.jpg  # koordinat desimal
exiftool -DateTimeOriginal -Make -Model foto.jpg
```

- Jika ada GPS, buat link `https://www.google.com/maps/search/?api=1&query=LAT,LNG`, **tetapi tetap verifikasi secara visual** karena GPS bisa dipalsukan atau tidak akurat.
- Media sosial (IG, FB, X, WA) biasanya **menghapus EXIF**. Jika EXIF kosong, lanjut ke langkah 3.
- Alternatif tanpa instalasi: Jimpl, Exifinfo (jangan unggah foto sensitif ke layanan pihak ketiga).

## 3. Ekstraksi Petunjuk Visual

Isi checklist ini sebelum memakai AI, supaya tidak terbawa bias tebakan AI.

| Kelompok | Yang diperhatikan | Petunjuk yang didapat |
|---|---|---|
| Teks | Papan nama, bahasa, aksara, nomor telepon (kode area), domain `.id/.my`, nama toko | Negara / kota |
| Jalan | Sisi kemudi (kiri/kanan), marka jalan, warna garis tepi, bollard, rambu, desain lampu jalan | Negara / wilayah |
| Kendaraan | Format & warna pelat nomor, merek dominan, angkot/ojek | Negara / provinsi |
| Infrastruktur | Tiang listrik, kabel, trotoar, saluran air, halte | Wilayah |
| Arsitektur | Bentuk atap, material, masjid/gereja/pura, ruko | Wilayah / budaya |
| Alam | Vegetasi, jenis tanah, gunung, pantai, garis cakrawala | Iklim / topografi |
| Matahari | Arah & panjang bayangan | Arah kompas, perkiraan jam, belahan bumi |
| Bisnis | Waralaba lokal, logo bank, SPBU (Pertamina, Shell, Petronas) | Negara / kota |

## 4. Kandidat Lokasi dari AI (Hipotesis)

**Tool:**
- **Picarta** (picarta.ai): prediksi koordinat dari pixel.
- **GeoSpy** (geospy.ai): prediksi wilayah dari analisis visual.
- **LLM multimodal** (Claude/GPT/Gemini): reasoning dari petunjuk.
- **Reverse image search:** Google Lens, Yandex, Bing Visual Search, TinEye (urutkan *oldest*). Jika foto yang sama sudah pernah dipublikasikan dengan keterangan lokasi, itu jalan pintas terbaik.

**Template prompt untuk LLM vision:**

```
Analisis foto ini untuk geolokasi. JANGAN langsung menebak.
1. Daftar semua petunjuk visual (teks, jalan, kendaraan, arsitektur, alam, bayangan).
2. Untuk tiap petunjuk: apa yang ditunjukkannya + tingkat keyakinan.
3. Beri 3 kandidat lokasi (negara > kota > kawasan) beserta alasannya.
4. Sebutkan fitur unik yang bisa dicari di Google Maps/Street View untuk memverifikasi tiap kandidat.
5. Sebutkan bukti yang akan MEMBANTAH tiap kandidat.
Jangan identifikasi orang di foto.
```

## 5. Persempit Area

- **Pencarian Google Maps:** cari teks yang terbaca di foto (nama toko + kota kandidat).
- **Overpass Turbo** (overpass-turbo.eu): cari kombinasi fitur di peta OSM. Contoh, masjid dalam radius 200 m dari SPBU di Kota Jombang:

```
[out:json][timeout:60];
area["name"="Jombang"]["boundary"="administrative"]->.a;
node["amenity"="fuel"](area.a)->.spbu;
nwr["amenity"="place_of_worship"]["religion"="muslim"](around.spbu:200);
out center;
```

- **SunCalc** (suncalc.org): cocokkan arah bayangan dengan arah jalan untuk memastikan orientasi kamera.
- **Citra satelit:** Google Earth (mode historis), Sentinel Hub. Cocokkan bentuk atap, lapangan, dan sungai.

## 6. Pencocokan di Google Maps / Street View

1. Buka kandidat: `https://www.google.com/maps/search/?api=1&query=LAT,LNG`
2. Masuk ke Street View: `https://www.google.com/maps/@?api=1&map_action=pano&viewpoint=LAT,LNG&heading=DERAJAT`
3. Putar `heading` sampai sudut pandang sama dengan foto.
4. Cocokkan **minimal 3 fitur independen** (contoh: bentuk tiang + papan toko + garis gunung).
5. Jika tidak ada Street View, pakai **Mapillary** (street-level crowdsourced) atau foto user di Google Maps.
6. Perhatikan **tanggal Street View**: bangunan bisa berubah, jadi pakai *time travel* jika tersedia.

## 7. Skor Keyakinan

| Level | Syarat |
|---|---|
| 🟢 **Terkonfirmasi** | ≥3 fitur unik cocok di Street View/satelit + sudut pandang sama |
| 🟡 **Kemungkinan besar** | 2 fitur cocok, atau AI + reverse search konsisten tetapi belum terlihat langsung |
| 🟠 **Kandidat** | Hanya cocok di level negara/kota berdasarkan petunjuk umum |
| 🔴 **Tidak diketahui** | Petunjuk tidak cukup, jadi katakan terus terang; jangan memaksakan tebakan |

## 8. Format Laporan

```markdown
## Hasil Geolokasi
- **Lokasi:** <nama tempat / kawasan>  (presisi dibatasi jika ada orang pribadi)
- **Koordinat:** <lat, lng> | Google Maps: <link>   (hanya untuk tempat publik)
- **Keyakinan:** 🟢/🟡/🟠/🔴
- **Fitur yang cocok:** 1) ... 2) ... 3) ...
- **Arah kamera:** <heading°>, **perkiraan waktu:** <dari bayangan>
- **Alur:** metadata → petunjuk → kandidat AI → verifikasi
- **Yang belum terverifikasi / batasan:** ...
- **Bukti:** hash file, screenshot Street View, arsip URL
```

Format JSON (untuk agent/otomasi):

```json
{
  "location_name": "",
  "lat": null, "lng": null,
  "precision": "country|city|district|exact",
  "confidence": "confirmed|likely|candidate|unknown",
  "matched_features": [],
  "camera_heading": null,
  "maps_url": "",
  "streetview_url": "",
  "limitations": "",
  "ethics_check": "public_place|own_photo|official_case|restricted_to_area"
}
```

---

## Peta Tool (dari README OSINT)

| Langkah | Kategori README | Tool |
|---|---|---|
| 1. Amankan bukti | Documentation & Evidence Capture | Hunchly, GoWitness, archive.today, yt-dlp |
| 2. Metadata | Metadata | ExifTool, Jimpl, Exifinfo, C2PA |
| 3. Keaslian foto | Deepfake & Synthetic Media | InVID/WeVerify, SynthID Detector, Forensically |
| 4. Kandidat AI | Images / Videos / Docs | Picarta, GeoSpy, Google Lens, Yandex, TinEye, Bing |
| 5. Persempit | Geolocation & Mapping | Overpass Turbo, SunCalc, Google Earth, Sentinel Hub |
| 6. Cocokkan | Geolocation & Mapping | Google Maps, Street View, Mapillary |
| Khusus video | Images / Videos / Docs | FFmpeg (keyframe), InVID keyframes |
| Khusus audio | Audio & Voice Analysis | thunderprint (petir → lokasi) |

