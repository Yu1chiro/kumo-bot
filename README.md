# Kumo Bot (Gemini) — natural, ringan untuk 512MB RAM
Jalankan: `pip install -r requirements.txt` lalu `python main.py` (isi `.env` dulu).
Aktifkan **Message Content Intent** di Developer Portal.

## Member (tanpa command)
- `kumo lu apa kabar` — dijawab tanpa tag
- `kumo temenin si @mira11 [30 menit]` — auto-balas mira beberapa menit; `Kumo stop` untuk berhenti
- `kumo panggil @mira` — Kumo nge-tag mira
- `kumo ingat aku suka kopi` / `kumo lupain` — catatan pribadi
- Di channel `ai-chat` / `general` Kumo nimbrung sendiri (sesekali me-reply)

## Sesi ngobrol
Setelah nama Kumo disebut sekali, Kumo lanjut membalas orang itu tanpa perlu dipanggil lagi (default 10 menit sejak balasan terakhir, env `SESSION_MINUTES`). `kumo stop` mengakhiri sesi.
Di channel `ai-chat`/`general`, Kumo juga ikut menanggapi obrolan antar-member sesuai konteks (peluang lebih tinggi untuk pertanyaan / banyak orang aktif; Gemini boleh diam).

## Owner/admin: `/kumo aktif | nonaktif | status | role | role_tambah | model | apikey`
Env opsional: `NIMBRUNG_PCT` (default 100), `OWNER_IDS`, `MODEL`.