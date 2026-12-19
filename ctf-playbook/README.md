# CTF Playbook

Kumpulan cheatsheet dan panduan praktis untuk menyelesaikan tantangan Capture The Flag (CTF), ditulis dalam bahasa Indonesia dengan gaya ringkas dan terstruktur.

Cocok sebagai referensi saat belajar, mengerjakan challenge, maupun mengikuti kompetisi seperti [picoCTF](https://picoctf.org), Cylab, dan LKS Cyber Security.

## Kategori

| Kategori | Cakupan |
|----------|---------|
| [Cryptography](Crypto/README.md) | Encoding, cipher klasik, XOR, hashing, dan kriptografi modern (RSA, AES, ECC). |
| [Reverse Engineering](Reverse-Engineering/README.md) | Analisis binary: format file, assembly, analisis statis dan dinamis. |
| [Web Exploitation](Web/README.md) | Dasar HTTP, kerentanan web umum, dan tools pendukung. |
| [Digital Forensics](Forensics/README.md) | Analisis file, metadata, steganografi, dan traffic jaringan. |
| [Binary Exploitation (Pwn)](Binary-Exploitation/README.md) | Eksploitasi memori pada binary: stack, proteksi, dan pwntools. |
| [Tools Bersama](Tools/README.md) | Tools lintas kategori (GDB, CyberChef, Linux CLI). |

## Struktur Repository

```
ctf-playbook/
├── README.md
├── TEMPLATE.md
├── Crypto/
├── Reverse-Engineering/
├── Web/
├── Forensics/
├── Binary-Exploitation/
└── Tools/
```

Setiap folder punya `README.md` sebagai navigasi dan satu file Markdown per topik.

## Format Materi

1. **Pengertian**: konsep atau fungsi tools
2. **Tools**: daftar tools dan fungsinya
3. **Command (CLI)**: command, parameter, contoh, dan output
4. **Tutorial (GUI / Online)**: tautan resmi dan langkah penggunaan
5. **Catatan CTF**: tips dan ciri challenge

Template lengkap: [TEMPLATE.md](TEMPLATE.md)

## Lingkungan

Contoh command ditulis untuk Linux/Kali Linux.

## Penafian

Seluruh panduan ditujukan untuk kompetisi CTF dan lingkungan pengujian yang memiliki izin. Jangan gunakan teknik di repository ini terhadap sistem tanpa izin tertulis dari pemiliknya.

## Status

Repository masih dalam pengembangan. Lihat status tiap materi di README kategori (🚧 Draft, ✅ Selesai).
