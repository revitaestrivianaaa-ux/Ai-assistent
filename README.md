copy .env.example .env# KampusKu (Python + Flask)

Pendamping mahasiswa: daftar tugas, asisten belajar AI, dan timer fokus.

## Cara menjalankan di VS Code
1. Buka folder ini di VS Code, lalu buka Terminal (Ctrl + `).
2. Buat virtual environment dan pasang paket:
   - Windows : `python -m venv .venv` lalu `.venv\Scripts\activate`
   - Mac/Linux: `python3 -m venv .venv` lalu `source .venv/bin/activate`
   - `pip install -r requirements.txt`
3. Salin `.env.example` menjadi `.env`, isi `ANTHROPIC_API_KEY`
   (buat di https://console.anthropic.com).
4. Jalankan: `python app.py`
5. Buka alamat yang tercetak di terminal.

## Akses dari HP / perangkat lain
- Satu Wi-Fi: buka `http://IP-LAPTOP:5000` (IP tampil di terminal).
  Jika tidak bisa, izinkan Python di Windows Firewall (jaringan Private).
- Dari mana saja: pakai tunnel, mis. `cloudflared tunnel --url http://localhost:5000`
  atau ngrok, atau deploy ke Render / Railway / PythonAnywhere.
- Di HP: menu browser > "Tambahkan ke layar utama".

## Catatan keamanan
- Jangan upload file `.env` ke GitHub (sudah ada di .gitignore).
- Server ini tanpa login. Kalau dibuka ke internet, tambahkan autentikasi,
  karena setiap permintaan AI memakai kuota API kamu.
- Data tersimpan di `data.json` di laptop, jadi sama di semua perangkat.
