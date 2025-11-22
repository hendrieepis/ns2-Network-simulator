# Panduan Penggunaan NS2 Network Simulator (Docker Version)

Panduan ini akan membantu Anda untuk mengunduh, menginstal, dan menjalankan NS2 Network Simulator menggunakan Docker.

## 1. Download File

Silakan unduh file-file berikut yang dibutuhkan:

1.  **NS2 Docker Image (Pilih salah satu saja)**
    *   Link: [Download ns2-ubuntu-2.35.tar.gz](https://e.pcloud.link/publink/show?code=XZJz4AZzeFUqqr7CnB82gYHtvpcsJ0EwbJX)			
    *   																		Link: [Download ns2-docker-package.tar.gz](https://e.pcloud.link/publink/show?code=XZkz4AZaNvEi5bggW5mKpj917EyL8NLew7V)
    *   *Isi: File image sistem operasi Ubuntu yang sudah berisi NS2.*

> **Catatan:** Simpan file tersebut dalam satu folder yang sama di komputer Anda.

## 2. Instalasi Docker

Sebelum menjalankan simulator, Anda perlu menginstal Docker Desktop atau Docker Engine.

### Windows & Mac
1.  Download **Docker Desktop** dari website resmi: [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
2.  Install seperti biasa (Next > Next > Finish).
3.  Setelah install, jalankan aplikasi **Docker Desktop**. Tunggu sampai statusnya "Running".

### Linux (Ubuntu/Debian)
Buka terminal dan jalankan perintah berikut:
```bash
sudo apt-get update
sudo apt-get install docker.io
sudo systemctl start docker
sudo usermod -aG docker $USER
```
*Note: Logout dan login kembali setelah menjalankan perintah terakhir.*

## 3. Setup dan Instalasi NS2

Buka terminal (Command Prompt / PowerShell di Windows, atau Terminal di Linux/Mac) dan arahkan ke folder tempat Anda menyimpan file yang didownload tadi.

### Langkah 1: Load Docker Image
Pertama, masukkan image NS2 ke dalam Docker Anda. Pastikan Anda berada di folder tempat Anda mendownload file.

```bash
docker load -i ns2-ubuntu-2.35.tar.gz
```
*Tunggu proses loading selesai (mungkin memakan waktu beberapa menit karena ukuran file sekitar 500MB).*

Verifikasi bahwa image sudah masuk:
```bash
docker images
```
Anda harus melihat `ns2-ubuntu` dalam daftar.

### Langkah 2: Extract Package & Jalankan
Ekstrak file package yang berisi script helper:

**Linux/Mac:**
```bash
# Ekstrak file
tar -xzf ns2-docker-package.tar.gz

# Masuk ke folder hasil ekstrak
cd ns2-docker-package

# Jalankan NS2
./run_ns2.sh -i
```

**Windows:**
1. Gunakan WinRAR atau 7-Zip untuk ekstrak `ns2-docker-package.tar.gz`.
2. Buka terminal/PowerShell dan masuk ke folder `ns2-docker-package` hasil ekstrak tadi.
3. Jalankan perintah manual di bawah ini.

## 4. Menjalankan Simulator

Ada dua cara untuk menggunakan simulator ini.

### Cara 1: Menggunakan Script Otomatis (Linux/Mac)
Jika Anda menggunakan Linux atau Mac, Anda bisa langsung menggunakan script yang disediakan:

```bash
./run_ns2.sh -i
```
Ini akan otomatis masuk ke dalam container NS2 (Interactive Mode).

### Cara 2: Manual (Windows/Linux/Mac)
Jalankan perintah berikut di terminal:

```bash
docker run -it --rm --name ns2-simulator ns2-ubuntu:2.35
```

## 5. Menjalankan Simulasi Contoh

Setelah Anda berhasil masuk ke dalam sistem (tandanya prompt terminal berubah menjadi `root@...:/workspace#`), Anda bisa mencoba menjalankan simulasi.

### Test Sederhana
```bash
ns test_ns2.tcl
```
Jika berhasil, akan muncul pesan "Simulation finished".

> **Catatan:** Script ini telah dimodifikasi untuk berjalan lancar di Docker. Hasil visualisasi tersimpan di `test_nam.nam`.

### Contoh Simulasi TCP
Masuk ke folder examples:
```bash
cd examples
ns simple_tcp.tcl
```

## Tips Tambahan

### Menyimpan Data Simulasi (Volume Mounting)
Agar file script TCL Anda di komputer host bisa dibaca oleh Docker, dan hasil simulasi bisa tersimpan, gunakan perintah ini saat menjalankan Docker:

**Linux/Mac:**
```bash
docker run -it --rm \
  -v $(pwd):/workspace \
  ns2-ubuntu:2.35
```

**Windows (PowerShell):**
```bash
docker run -it --rm `
  -v ${PWD}:/workspace `
  ns2-ubuntu:2.35
```

Dengan cara ini, folder saat ini di komputer Anda akan terhubung ke folder `/workspace` di dalam Docker.

### Keluar dari Simulator
Ketik `exit` untuk keluar dari mode Docker.
