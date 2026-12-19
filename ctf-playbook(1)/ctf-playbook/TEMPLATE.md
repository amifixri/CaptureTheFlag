# Template Materi

Salin template ini untuk setiap materi baru. Hapus bagian yang tidak relevan (misalnya bagian D untuk tools CLI murni).

````markdown
# Judul Materi

## A. Pengertian
Penjelasan singkat konsep atau fungsi tools.

## B. Tools
| Tool | Fungsi |
|------|--------|
| nama-tool | fungsi singkat |

## C. Command (CLI)
**Command**
```bash
tool [opsi] <target>
```
**Fungsi:** apa yang dilakukan command.

| Parameter | Penjelasan |
|-----------|------------|
| `-x` | keterangan |

**Contoh penggunaan**
```bash
tool -x file.txt
```
**Contoh output**
```
output singkat
```

## D. Tutorial Penggunaan (GUI / Online Tools)
- Tool: [Nama](https://tautan-resmi)
- Fungsi:
- Langkah:
  1. ...
- Contoh input:
- Cara membaca output:

## E. Catatan CTF
- Tips, ciri challenge, dan hal yang perlu diperhatikan.
````

## Aturan Penulisan
- Bahasa Indonesia, ringkas, praktis.
- Hanya command dan parameter yang benar-benar ada; verifikasi dengan `--help` atau `man`.
- Tautan online tools harus tautan resmi.
- Contoh memakai lingkungan Linux/Kali Linux.
- Hindari duplikasi: jika tools dipakai lintas kategori, bahas di `Tools/` lalu tautkan.
