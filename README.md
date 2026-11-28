# Overlay TikTok LIVE — boyYy × Valorant Jett

```
overlay.html                 ← overlay utama 1920×1080 (transparan)
assets/jett-fullportrait.png ← portrait resmi (valorant-api.com), dipakai lokal
sociabuzz/alert.html         ← tempel ke kotak HTML (SociaBuzz Custom Alert)
sociabuzz/alert.css          ← tempel ke kotak CSS
sociabuzz/alert-preview.html ← buka di browser buat lihat alert
```

## OBS / TikTok LIVE Studio
1. Tambah **Browser Source** → centang *Local file* → pilih `overlay.html`.
2. Width `1920`, Height `1080`. Taruh layer ini **di atas** Game Capture.
3. Ubah skor lewat URL (matikan *Local file*, isi URL manual):
   `file:///D:/DokumenRaditya/Overlay/overlay.html?w=5&l=2&name=boyYy`

| Param | Contoh | Fungsi |
|---|---|---|
| `w`, `l` | `w=5&l=2` | skor Win / Loss (winrate dihitung otomatis) |
| `name` | `name=boyYy` | handle & teks hero |
| `link` | `link=sociabuzz.com/boyyy` | link donate |
| `tag` | `tag=VALORANT // JETT MAIN` | sub-tag di bawah nama |
| `hold` | `hold=4.5` | detik per teks tengah |
| `jett` | `jett=0` | sembunyikan Jett |
| `preview` | `preview=1` | background dummy buat cek posisi |

## SociaBuzz
TRIBE → Overlay Live Streaming → Alert → Custom → aktifkan Custom HTML & CSS →
tempel `alert.html` & `alert.css` → Simpan → salin Overlay Link → Browser Source di OBS, posisi **top-center** (di bawah skor ronde).
