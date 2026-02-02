# 🤖 Bot WhatsApp Lengkap

Bot WhatsApp dengan berbagai fitur lengkap menggunakan Baileys.

## ✨ Fitur Utama

### 🎮 Fun & Games
- ✅ Sticker Maker (gambar ke sticker)
- ✅ Sticker to Image
- ✅ Text to Speech
- ✅ Random Quotes
- ✅ Random Meme

### 📥 Downloader
- ✅ YouTube MP3/MP4
- ✅ Play musik dari YouTube
- ✅ Instagram Downloader
- ✅ TikTok Downloader
- ✅ Mediafire Downloader

### 🔍 Search & Info
- ✅ YouTube Search
- ✅ Google Search
- ✅ Wikipedia Search
- ✅ Info Cuaca
- ✅ Kalkulator

### 👥 Group Management (Admin Only)
- ✅ Kick/Add Members
- ✅ Promote/Demote Admin
- ✅ Tag All Members
- ✅ Hidden Tag
- ✅ Group Open/Close
- ✅ Get Group Link
- ✅ Change Group Photo
- ✅ Change Group Name & Description

### 🛡️ Admin Features
- ✅ Anti-Link (auto kick)
- ✅ Welcome/Goodbye Message
- ✅ Anti-Spam
- ✅ NSFW Filter
- ✅ Auto Read Messages
- ✅ Auto Typing

### ℹ️ Other
- ✅ Owner Info
- ✅ Ping/Speed Test
- ✅ Runtime Info
- ✅ Donation Info

## 🚀 Instalasi

1. **Clone atau Download Repository**

2. **Install Dependencies**
```bash
npm install
```

3. **Konfigurasi Bot**
Edit file `main.js` bagian config:
```javascript
const config = {
    botName: '🤖 Bot WhatsApp',
    ownerNumber: '62xxxxx@s.whatsapp.net', // Ganti dengan nomor owner
    prefix: '!',
    autoRead: true,
    autoTyping: true,
    autoRecording: false
};
```

4. **Jalankan Bot**
```bash
npm start
```

5. **Scan QR Code**
Scan QR Code yang muncul di terminal menggunakan WhatsApp

## 📝 Cara Penggunaan

### Command Dasar
- `!menu` - Menampilkan menu utama
- `!help` - Alias untuk menu

### Contoh Penggunaan

**Sticker Maker:**
```
Kirim gambar dengan caption: !sticker
atau
Reply gambar dengan: !sticker
```

**Download Musik:**
```
!play dj tiktok viral
```

**YouTube Search:**
```
!ytsearch tutorial javascript
```

**Tag All (Admin Only):**
```
!tagall
```

**Kick Member (Admin Only):**
```
!kick @user
```

**Anti-Link:**
```
!antilink on
!antilink off
```

**Kalkulator:**
```
!kalkulator 10 + 20 * 3
```

## 🛠️ Dependencies

- `@whiskeysockets/baileys` - Library WhatsApp Web
- `qrcode-terminal` - Generate QR Code di terminal
- `pino` - Logger
- `axios` - HTTP Client
- `ytdl-core` - YouTube Downloader
- `yt-search` - YouTube Search
- `cheerio` - Web Scraping
- `ffmpeg` - Media Processing

## ⚙️ Konfigurasi

### Prefix
Default prefix adalah `!`. Bisa diubah di config:
```javascript
prefix: '!'  // ubah sesuai keinginan
```

### Auto Read
Auto read pesan yang masuk:
```javascript
autoRead: true  // false untuk disable
```

### Auto Typing
Simulasi typing saat memproses command:
```javascript
autoTyping: true  // false untuk disable
```

## 📌 Fitur Group Admin

Semua fitur admin memerlukan:
1. User harus admin grup
2. Bot harus admin grup (untuk kick, promote, demote, dll)

## 💾 Database

Bot menggunakan file `database.json` untuk menyimpan:
- Setting grup (antilink, welcome, dll)
- Data users
- Settings lainnya

Untuk production, disarankan menggunakan database proper seperti MongoDB atau MySQL.

## 🔒 Keamanan

- Input calculator sudah di-sanitize
- Anti-link mencegah spam link grup lain
- Command admin hanya bisa diakses oleh admin grup

## 📞 Support

Jika ada pertanyaan atau issue, silahkan hubungi owner bot.

## 📄 License

ISC License

## 🙏 Credits

- Baileys Library
- All NPM Package Contributors

---

**Selamat Menggunakan! 🎉**
