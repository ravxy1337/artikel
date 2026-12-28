---
title: "Belajar Command Line untuk Pemula: Dari Nol Sampai Bisa"
date: 2026-09-29
author: "RavxyTech"
tags: ["command line", "linux", "terminal", "pemula", "cyber security", "dasar komputer"]
categories: ["Edukasi", "Linux"]
description: "Panduan belajar command line dari nol untuk pemula, cocok buat yang ingin mulai belajar cyber security, programming, atau administrasi sistem. Dibahas dengan bahasa santai dan mudah dipahami."
cover:
  image: "/images/cmdline.webp"
  alt: "Belajar Command Line untuk Pemula"
  caption: "Terminal itu bukan sesuatu yang menakutkan, justru di sinilah semua hal menarik dimulai."
  relative: false
  hiddenInSingle: true
draft: false
---

Kalau kamu pernah lihat orang mengetik perintah di layar hitam penuh teks dan berpikir itu sesuatu yang rumit dan hanya bisa dilakukan oleh orang tertentu, kamu nggak sendirian. Kebanyakan orang yang pertama kali melihat tampilan terminal memang merasa asing, bahkan sedikit takut. Tapi kenyataannya, command line itu bisa dipelajari oleh siapa saja, termasuk kamu yang baru mulai dan belum pernah menyentuh terminal sama sekali.

Artikel ini ditulis untuk siapa pun yang mau mulai belajar command line dari nol, entah itu karena mau masuk ke dunia cyber security, programming, administrasi sistem, atau sekadar penasaran. Nggak ada syarat khusus di sini, yang penting mau baca dan mau coba.

---

## Command Line Itu Apa Sih

Command line, atau yang sering disebut juga terminal, shell, atau CLI (Command Line Interface), adalah cara berinteraksi dengan komputer menggunakan teks. Bedanya dengan antarmuka grafis yang biasa kamu pakai sehari-hari, di command line kamu mengetik perintah lalu menekan Enter, dan komputer akan langsung merespons.

Mungkin terdengar kuno, tapi justru di sinilah kekuatannya. Dengan satu baris perintah, kamu bisa melakukan hal-hal yang butuh puluhan klik kalau dilakukan lewat antarmuka grafis. Banyak server di dunia ini dikelola sepenuhnya lewat command line karena efisien, ringan, dan bisa diotomasi.

Di Linux dan macOS, aplikasi terminal sudah tersedia bawaan. Di Windows, kamu bisa pakai Command Prompt, PowerShell, atau kalau ingin pengalaman lebih dekat dengan Linux, ada WSL (Windows Subsystem for Linux) yang bisa diinstall gratis.

---

## Kenapa Harus Belajar Command Line

Kalau kamu mau serius belajar cyber security, ini hampir wajib dikuasai. Tools seperti Nmap, Metasploit, Burp Suite versi CLI, Nikto, semua dijalankan dari terminal. Bukan berarti kamu nggak bisa jalan tanpa ini, tapi kemampuanmu akan sangat terbatas kalau command line masih asing.

Selain cyber security, banyak hal lain yang jadi lebih mudah kalau kamu bisa pakai terminal. Mengatur file dalam jumlah besar, menjalankan skrip otomatisasi, terhubung ke server jarak jauh, debug masalah jaringan, semua itu lebih cepat dan lebih efisien lewat command line dibanding cara lain mana pun.

---

## Cara Membaca Perintah di Terminal

Sebelum mulai mengetik perintah, ada baiknya paham dulu bagaimana cara membaca sintaksnya supaya nggak bingung nanti.

Struktur dasar sebuah perintah di Linux biasanya seperti ini:

```
perintah [opsi] [argumen]
```

Contoh nyatanya:

```bash
ls -la /home/user
```

Di sini `ls` adalah perintah untuk melihat daftar file, `-la` adalah opsi (l untuk format panjang, a untuk menampilkan file tersembunyi), dan `/home/user` adalah argumen yang memberitahu `ls` harus melihat ke folder mana. Tanda kurung kotak di sintaks dokumentasi artinya opsional, boleh dipakai atau tidak.

Kalau kamu bingung fungsi suatu perintah, ketik `man` diikuti nama perintahnya, misalnya `man ls`, dan kamu akan dapat penjelasan lengkapnya. Tekan `q` untuk keluar dari halaman manual tersebut.

---

## Perintah-Perintah yang Wajib Kamu Kenal

### Navigasi Direktori

Semua dimulai dari sini. Di terminal, kamu bergerak dari satu folder ke folder lain menggunakan perintah.

```bash
pwd
```

Perintah ini menampilkan kamu sedang berada di direktori mana saat ini. PWD singkatan dari "print working directory". Berguna kalau kamu sudah berpindah-pindah folder dan lupa posisi sekarang di mana.

```bash
ls
ls -l
ls -la
ls -lh
```

Dipakai untuk melihat isi folder. Tambahkan `-l` untuk tampilan detail lengkap termasuk izin dan ukuran file, `-a` untuk melihat file tersembunyi yang namanya diawali titik, `-h` membuat ukuran file lebih mudah dibaca (tampil sebagai KB, MB, bukan byte mentah). Semua bisa digabung sesuka hati.

```bash
cd nama-folder
cd ..
cd ~
cd -
```

CD adalah "change directory", dipakai untuk berpindah folder. `cd ..` untuk naik satu level ke atas, `cd ~` untuk langsung balik ke home directory kamu, dan `cd -` ini yang sering dilupakan orang, fungsinya untuk balik ke direktori sebelumnya, berguna banget kalau kamu lagi bolak-balik antara dua folder yang letaknya jauh.

```bash
tree
tree -L 2
```

`tree` menampilkan isi direktori dalam bentuk struktur pohon yang lebih mudah dibaca. Opsi `-L 2` membatasi kedalaman tampilan hanya sampai 2 level. Kalau belum terinstall, pasang dulu dengan `sudo apt install tree` di Debian/Ubuntu.

---

### Membuat dan Menghapus File atau Folder

```bash
mkdir nama-folder
mkdir -p proyek/src/utils
```

Dipakai untuk membuat folder baru. Opsi `-p` memungkinkan membuat beberapa folder bersarang sekaligus dalam satu perintah. Kalau salah satu folder di tengah path belum ada, `-p` akan otomatis membuatnya.

```bash
touch nama-file.txt
touch file1.txt file2.txt file3.txt
```

Membuat file kosong baru. Bisa membuat banyak file sekaligus dalam satu perintah dengan menuliskan beberapa nama file yang dipisah spasi. Kalau file sudah ada, perintah ini hanya memperbarui timestamp tanpa mengubah isinya.

```bash
rm nama-file.txt
rm -i nama-file.txt
rm -rf nama-folder
```

Dipakai untuk menghapus file. Tambahkan `-i` supaya terminal meminta konfirmasi sebelum setiap penghapusan, opsi yang bagus kalau mau lebih hati-hati. `rm -rf nama-folder` menghapus folder beserta seluruh isinya secara paksa tanpa konfirmasi. Perintah ini sangat berbahaya kalau salah ketik karena tidak ada recycle bin di terminal.

```bash
cp file-asal file-tujuan
cp -r folder-asal folder-tujuan
cp -v file-asal folder-tujuan/
```

Untuk menyalin file ke lokasi lain. `-r` dipakai untuk menyalin folder beserta seluruh isinya, `-v` menampilkan nama file yang sedang disalin sehingga kamu bisa memantau prosesnya.

```bash
mv file-lama lokasi-baru/
mv nama-lama.txt nama-baru.txt
mv *.log /var/log/arsip/
```

Bisa dipakai untuk memindahkan file atau sekadar mengganti nama. Kalau tujuannya folder yang berbeda, file akan dipindahkan. Kalau tujuannya nama berbeda di direktori yang sama, hasilnya adalah rename. Tanda bintang (`*`) berfungsi sebagai wildcard yang cocok dengan semua file yang punya pola nama tertentu.

```bash
ln -s /path/file-asli nama-symlink
```

Membuat symbolic link atau biasa disebut symlink, semacam shortcut di Linux. Symlink menunjuk ke file atau folder aslinya tanpa menyalin isinya. Berguna untuk membuat jalur akses yang lebih pendek ke file yang letaknya dalam.

---

### Melihat dan Mengedit Isi File

```bash
cat nama-file.txt
cat -n nama-file.txt
```

Menampilkan seluruh isi file sekaligus di terminal. Tambahkan `-n` supaya setiap baris ditampilkan dengan nomor barisnya. Cocok untuk file yang pendek. Kalau filenya panjang, lebih baik pakai perintah di bawah.

```bash
less nama-file.txt
```

Menampilkan isi file dengan tampilan yang bisa di-scroll ke atas dan ke bawah. Tekan spasi untuk ke halaman berikutnya, `b` untuk kembali, `/kata` untuk mencari teks di dalam file, dan `q` untuk keluar. Ini pilihan paling nyaman untuk baca file panjang di terminal.

```bash
more nama-file.txt
```

Mirip dengan `less` tapi lebih sederhana, cuma bisa scroll ke bawah. Kalau sudah sampai akhir file, otomatis keluar.

```bash
head -n 20 nama-file.txt
tail -n 20 nama-file.txt
tail -f /var/log/syslog
```

`head` menampilkan baris-baris pertama dari sebuah file, `tail` menampilkan baris-baris terakhirnya. Angka setelah `-n` menentukan berapa baris yang ditampilkan. `tail -f` sangat berguna saat memonitor log yang terus bertambah secara real-time, tekan `Ctrl+C` untuk berhenti.

```bash
wc -l nama-file.txt
wc -w nama-file.txt
```

`wc` singkatan dari "word count". Opsi `-l` menghitung jumlah baris, `-w` menghitung jumlah kata. Sering dipakai dikombinasikan dengan pipe, misalnya `cat file.txt | wc -l` untuk tahu ada berapa baris di sebuah file.

```bash
diff file-lama.txt file-baru.txt
```

Membandingkan dua file baris per baris dan menampilkan perbedaannya. Sangat berguna untuk melihat apa yang berubah antara dua versi file.

Untuk mengedit file, ada beberapa text editor yang bisa dipakai langsung dari terminal. Dua yang paling umum adalah `nano` dan `vim`. Kalau baru mulai, `nano` jauh lebih ramah untuk pemula.

```bash
nano nama-file.txt
```

Tekan `Ctrl+O` untuk menyimpan, `Ctrl+W` untuk mencari teks di dalam file, dan `Ctrl+X` untuk keluar dari nano.

```bash
vim nama-file.txt
```

Vim punya reputasi susah dipakai untuk pemula, tapi sebenarnya cukup simpel kalau sudah tahu dasarnya. Saat baru buka vim, kamu masuk ke mode normal. Tekan `i` untuk masuk ke mode insert supaya bisa mengetik. Setelah selesai, tekan `Esc` untuk kembali ke mode normal, lalu ketik `:wq` untuk simpan dan keluar, atau `:q!` untuk keluar tanpa menyimpan.

---

### Mencari File dan Teks

```bash
find /lokasi -name "nama-file.txt"
find . -name "*.log"
find /home -type f -size +10M
find . -name "*.txt" -mtime -7
```

Mencari file berdasarkan berbagai kriteria. `-name` untuk mencari berdasarkan nama (bisa pakai wildcard `*`), `-type f` artinya hanya cari file (bukan folder), `-size +10M` berarti lebih besar dari 10MB, dan `-mtime -7` berarti file yang dimodifikasi dalam 7 hari terakhir. Kombinasi ini sangat powerful untuk audit file di sistem.

```bash
grep "kata-yang-dicari" nama-file.txt
grep -r "password" /etc/
grep -i "error" app.log
grep -n "function" script.py
grep -v "#" config.txt
```

Mencari baris yang mengandung kata atau pola tertentu. `-r` untuk mencari rekursif di seluruh folder, `-i` untuk case-insensitive (tidak peduli huruf besar/kecil), `-n` menampilkan nomor baris dari setiap hasil yang ditemukan, dan `-v` untuk menampilkan baris yang justru tidak mengandung kata tersebut, berguna untuk menyaring komentar atau baris kosong.

```bash
locate nama-file
```

Alternatif `find` yang jauh lebih cepat karena mencari dari database index yang sudah dibuat sebelumnya. Kekurangannya, hasil pencarian bisa sedikit ketinggalan kalau file baru saja dibuat. Jalankan `sudo updatedb` untuk memperbarui databasenya.

---

### Izin File

Di Linux, setiap file dan folder punya pengaturan izin yang menentukan siapa yang boleh membaca, menulis, atau mengeksekusinya. Saat kamu menjalankan `ls -l`, kamu akan melihat baris seperti ini:

```
-rwxr-xr-- 1 user group 1234 Sep 29 19:00 script.sh
```

Karakter di awal itu adalah izin akses. `r` artinya read (baca), `w` artinya write (tulis), `x` artinya execute (jalankan). Ada tiga kelompok: pemilik file, grup, dan pengguna lainnya.

```bash
chmod +x script.sh
```

Perintah ini menambahkan izin eksekusi pada sebuah file. Kamu perlu ini kalau mau menjalankan script yang baru kamu buat. Izin juga bisa diatur dengan angka, misalnya `chmod 755 script.sh` yang memberikan izin penuh ke pemilik dan izin baca+eksekusi ke yang lain.

```bash
chown user:group nama-file
```

Dipakai untuk mengubah pemilik sebuah file atau folder.

---

### Proses dan Sistem

```bash
ps aux
ps aux | grep nama-proses
```

Menampilkan semua proses yang sedang berjalan di sistem beserta detail seperti PID, penggunaan CPU, penggunaan memori, dan nama perintahnya. Kombinasikan dengan `grep` untuk mencari proses tertentu.

```bash
top
htop
```

Tampilan real-time dari semua proses yang berjalan, mirip dengan Task Manager di Windows. `htop` adalah versi yang lebih modern dan lebih nyaman dilihat, tapi perlu diinstall dulu. Di `top`, tekan `k` lalu masukkan PID untuk kill proses langsung dari tampilan ini, dan `q` untuk keluar.

```bash
kill PID
kill -9 PID
killall nama-proses
```

Menghentikan proses berdasarkan PID. `kill -9` adalah sinyal SIGKILL yang memaksa proses dihentikan tanpa bisa menolak. `killall` menghentikan semua proses dengan nama yang sama sekaligus, lebih praktis dari pada harus kill satu per satu.

```bash
jobs
bg %1
fg %1
```

Saat kamu menjalankan perintah dan menekan `Ctrl+Z`, proses akan dipindahkan ke background dalam keadaan suspended. `jobs` menampilkan daftar proses background, `bg` melanjutkan proses yang suspended di background, dan `fg` memindahkannya kembali ke foreground.

```bash
nohup perintah &
```

Menjalankan perintah di background dan membuatnya tetap berjalan meskipun kamu menutup terminal. Tanda `&` di akhir yang menaruhnya ke background, sedangkan `nohup` mencegahnya berhenti saat sesi terminal ditutup.

```bash
df -h
du -sh nama-folder
du -sh /*
```

`df -h` menampilkan penggunaan disk per partisi. `du -sh` menampilkan total ukuran sebuah folder beserta isinya. Kalau mau tahu folder mana yang paling banyak makan ruang disk, `du -sh /*` memberikan gambaran ukuran setiap direktori di root.

```bash
free -h
```

Menampilkan informasi penggunaan memori RAM dan swap saat ini.

```bash
uname -a
hostname
uptime
whoami
date
```

Perintah-perintah informatif yang sering berguna. `uname -a` menampilkan info kernel dan arsitektur sistem, `hostname` menampilkan nama komputer, `uptime` menampilkan sudah berapa lama sistem berjalan sejak terakhir dinyalakan, `whoami` menampilkan nama user yang sedang aktif, dan `date` menampilkan waktu dan tanggal saat ini.

---

### Jaringan

```bash
ping google.com
ping -c 4 google.com
```

Mengecek apakah sebuah host bisa dijangkau dari komputermu. Opsi `-c 4` membatasi jumlah paket yang dikirim menjadi 4 saja, jadi tidak perlu tekan `Ctrl+C` untuk menghentikannya secara manual.

```bash
ifconfig
ip addr
ip addr show eth0
```

Menampilkan informasi interface jaringan termasuk IP address. Di distribusi Linux modern, `ip addr` lebih umum dipakai dibanding `ifconfig`. Tambahkan nama interface seperti `eth0` atau `wlan0` untuk melihat info interface tertentu saja.

```bash
ip route
route -n
```

Menampilkan tabel routing jaringan, berguna untuk memahami ke mana traffic jaringan diarahkan.

```bash
netstat -tulnp
ss -tulnp
```

Menampilkan semua port yang sedang mendengarkan koneksi di sistem. `ss` adalah versi modern dari `netstat`. Opsi `-t` untuk TCP, `-u` untuk UDP, `-l` untuk yang sedang listen, `-n` menampilkan nomor port bukan nama layanan, dan `-p` menampilkan proses yang menggunakan port tersebut.

```bash
traceroute google.com
```

Menampilkan rute yang dilewati paket data dari komputermu menuju host tujuan, beserta waktu respons di setiap hop-nya. Berguna untuk mendiagnosis di mana koneksi bermasalah.

```bash
nslookup google.com
dig google.com
dig google.com MX
```

Dipakai untuk query DNS. `nslookup` lebih simpel, `dig` memberikan output yang lebih detail dan banyak opsi. Kalau mau cek record MX (mail server), record A, atau record lainnya, `dig` adalah pilihan yang tepat.

```bash
curl https://example.com
curl -I https://example.com
curl -X POST -d "data=nilai" https://api.example.com
curl -o output.html https://example.com
```

Salah satu tools paling serbaguna di terminal. `-I` untuk melihat header HTTP saja tanpa body, `-X POST` untuk mengirim request POST, `-d` untuk mengirim data, dan `-o` untuk menyimpan output ke file. Sangat berguna untuk testing API dan analisis respons server.

```bash
wget https://example.com/file.zip
wget -r -l 2 https://example.com
```

Mengunduh file dari internet. `-r` untuk download rekursif dan `-l 2` membatasi kedalaman rekursi. Berguna juga untuk mengunduh seluruh halaman web secara offline.

---

### Pipe dan Redirect

Ini salah satu fitur paling powerful di command line yang membuat semuanya jauh lebih fleksibel.

Karakter `|` (pipe) menghubungkan output dari satu perintah ke input perintah lainnya. Misalnya:

```bash
ps aux | grep firefox
ls -la | sort -k5 -n
cat file.txt | tr 'a-z' 'A-Z'
```

Pipe memungkinkan kamu membangun rantai perintah yang panjang. `sort -k5 -n` mengurutkan berdasarkan kolom ke-5 secara numerik, dan `tr` mengubah karakter (dalam contoh ini mengubah huruf kecil jadi huruf besar).

Karakter `>` dipakai untuk mengarahkan output ke sebuah file:

```bash
ls -la > daftar-file.txt
ls -la >> daftar-file.txt
perintah 2> error.txt
perintah > output.txt 2>&1
```

`>` menimpa isi file kalau sudah ada, `>>` menambahkan ke akhir file tanpa menghapus yang lama. `2>` mengarahkan pesan error (stderr) ke file terpisah, dan `2>&1` menggabungkan stderr ke dalam stdout sehingga keduanya masuk ke file yang sama.

Kombinasi keduanya bisa sangat berguna:

```bash
cat /var/log/syslog | grep "error" | tail -n 50 > error-log.txt
```

Perintah di atas mengambil log sistem, menyaring baris yang mengandung kata "error", mengambil 50 baris terakhirnya, lalu menyimpannya ke file baru.

---

### Arsip dan Kompresi

Sangat sering dipakai untuk membuat backup, mendistribusikan file, atau menghemat ruang disk.

```bash
tar -cvf arsip.tar folder/
tar -czvf arsip.tar.gz folder/
tar -cjvf arsip.tar.bz2 folder/
```

`tar` adalah perintah utama untuk membuat arsip. Opsi `-c` untuk create, `-v` untuk verbose (tampilkan proses), `-f` untuk menentukan nama file output. Tambahkan `-z` untuk kompresi gzip (menghasilkan `.tar.gz`) atau `-j` untuk kompresi bzip2 yang lebih lambat tapi lebih kecil hasilnya.

```bash
tar -xvf arsip.tar
tar -xzvf arsip.tar.gz
tar -xzvf arsip.tar.gz -C /lokasi/tujuan/
```

Untuk mengekstrak arsip. Ganti `-c` dengan `-x` untuk extract. Opsi `-C` menentukan folder tujuan ekstraksi, kalau tidak ditentukan akan diekstrak di direktori saat ini.

```bash
tar -tvf arsip.tar.gz
```

Melihat daftar isi arsip tanpa mengekstraknya, berguna untuk memastikan isi file sebelum diekstrak.

```bash
gzip nama-file
gunzip nama-file.gz
zip arsip.zip file1 file2
unzip arsip.zip
```

`gzip` mengkompres file tunggal, `zip` bisa menggabungkan beberapa file ke dalam satu arsip zip yang juga kompatibel dengan Windows.

---

### Environment Variables

Environment variable adalah variabel yang tersedia di seluruh sesi terminal dan banyak dipakai oleh program untuk konfigurasi.

```bash
printenv
env
```

Menampilkan semua environment variable yang aktif saat ini beserta nilainya.

```bash
echo $HOME
echo $PATH
echo $USER
echo $SHELL
```

Menampilkan nilai dari variabel tertentu. `$HOME` adalah path ke home directory kamu, `$PATH` berisi daftar direktori tempat sistem mencari program yang kamu ketik, `$USER` adalah nama user aktif, dan `$SHELL` menunjukkan shell yang sedang dipakai.

```bash
export NAMA_VAR="nilai"
export API_KEY="abc123xyz"
```

Membuat atau mengubah environment variable. Variabel yang diset dengan `export` akan tersedia untuk proses anak (child process) yang dijalankan dari sesi tersebut. Tapi perlu diingat, variabel ini akan hilang begitu terminal ditutup kecuali kamu menambahkannya ke file konfigurasi shell seperti `~/.bashrc` atau `~/.zshrc`.

```bash
echo 'export PATH=$PATH:/lokasi/baru' >> ~/.bashrc
source ~/.bashrc
```

Cara menambahkan path baru ke `$PATH` secara permanen. `source` atau `. ~/.bashrc` memuat ulang file konfigurasi tanpa perlu menutup dan membuka terminal baru.

---

### SSH dan Akses Remote

SSH (Secure Shell) adalah cara paling umum untuk terhubung ke server jarak jauh secara aman lewat terminal. Di dunia cyber security, kemampuan ini wajib dikuasai.

```bash
ssh user@ip-server
ssh user@192.168.1.10
ssh -p 2222 user@ip-server
```

Terhubung ke server remote. Ganti `user` dengan nama user di server tujuan dan `ip-server` dengan IP atau domain servernya. Opsi `-p` dipakai kalau server SSH tidak menggunakan port default 22.

```bash
ssh-keygen -t rsa -b 4096
```

Membuat pasangan kunci SSH (public dan private key). Ini adalah cara autentikasi yang lebih aman dibanding password biasa. Setelah kunci dibuat, simpan private key di komputermu dan copy public key ke server.

```bash
ssh-copy-id user@ip-server
```

Otomatis menyalin public key ke server tujuan sehingga kamu bisa login tanpa password lagi.

```bash
scp file.txt user@ip-server:/home/user/
scp user@ip-server:/var/log/app.log ./
```

SCP (Secure Copy) dipakai untuk menyalin file antara komputer lokal dan server remote lewat koneksi SSH yang terenkripsi.

```bash
rsync -avz folder/ user@ip-server:/backup/
```

`rsync` adalah alternatif SCP yang lebih pintar, hanya menyalin file yang berubah saja sehingga jauh lebih efisien untuk sinkronisasi folder yang besar.

---

### Manajemen User dan Grup

Kalau kamu mengelola sistem Linux, memahami manajemen user adalah keharusan.

```bash
who
w
last
```

`who` menampilkan siapa saja yang sedang login ke sistem, `w` lebih detail termasuk apa yang sedang mereka lakukan, dan `last` menampilkan riwayat login terakhir.

```bash
sudo adduser namauser
sudo deluser namauser
```

Membuat dan menghapus user. `sudo` diperlukan karena ini operasi administratif. Saat `adduser` dijalankan, sistem akan memandu kamu mengisi informasi user baru.

```bash
passwd
passwd namauser
```

Mengubah password. Kalau dijalankan tanpa argumen, mengubah password user yang sedang aktif. Dengan argumen nama user, mengubah password user tersebut (butuh hak sudo).

```bash
sudo usermod -aG sudo namauser
sudo usermod -aG docker namauser
```

Menambahkan user ke dalam grup tertentu. `-aG` artinya append ke grup (tambahkan, jangan ganti). Ini cara yang dipakai untuk memberikan akses sudo ke user biasa atau akses ke layanan tertentu seperti Docker.

```bash
groups namauser
id namauser
```

Melihat daftar grup yang diikuti oleh seorang user. `id` memberikan informasi lebih lengkap termasuk UID dan GID.

---

## Tips Biar Lebih Cepat Pakai Terminal

Beberapa kebiasaan kecil yang bisa menghemat banyak waktu saat bekerja di terminal:

- Tekan **Tab** untuk autocomplete nama file atau perintah, kalau ada lebih dari satu kemungkinan, tekan Tab dua kali untuk melihat daftarnya.
- Tekan **panah atas** untuk mengulang perintah yang sebelumnya pernah diketik, panah bawah untuk kembali ke yang lebih baru.
- Ketik `history` untuk melihat riwayat seluruh perintah. Tambahkan `history | grep ssh` untuk mencari perintah tertentu dari riwayat.
- `Ctrl+C` untuk menghentikan perintah yang sedang berjalan.
- `Ctrl+L` untuk membersihkan layar terminal tanpa menghilangkan riwayat.
- `Ctrl+A` untuk memindahkan kursor ke awal baris, `Ctrl+E` ke akhir baris.
- `Ctrl+R` untuk mencari perintah dari riwayat secara interaktif, mulai ketik dan terminal akan menampilkan perintah yang cocok.
- Tanda `~` adalah shortcut untuk direktori home kamu, jadi `cd ~/Documents` sama dengan `cd /home/namauser/Documents`.
- Gunakan `alias` untuk membuat shortcut perintah yang panjang. Contohnya `alias ll='ls -la'` membuat perintah `ll` yang lebih pendek.
- Tambahkan `alias` ke dalam `~/.bashrc` supaya shortcut tersebut tersedia setiap kali kamu membuka terminal baru.

---

## Shell Scripting: Langkah Awal Otomasi

Setelah terbiasa dengan perintah-perintah di atas, langkah selanjutnya yang sangat berguna adalah belajar menggabungkan perintah tersebut ke dalam sebuah script. Script adalah file teks berisi kumpulan perintah yang bisa dijalankan sekaligus secara otomatis.

Buat file baru dengan teks editor:

```bash
nano halo.sh
```

Lalu isi dengan konten seperti ini:

```bash
#!/bin/bash
# Baris pertama ini disebut shebang, memberitahu sistem untuk menggunakan bash sebagai interpreter

echo "Halo, $(whoami)!"
echo "Sekarang jam $(date +%H:%M)"
echo "Kamu sedang berada di: $(pwd)"
```

Simpan file, lalu berikan izin eksekusi dan jalankan:

```bash
chmod +x halo.sh
./halo.sh
```

Script sudah berjalan. Ini adalah dasar dari semua otomasi di Linux. Dari sini bisa dikembangkan dengan kondisi `if`, perulangan `for` dan `while`, serta input dari pengguna.

```bash
#!/bin/bash

# Contoh kondisi
if [ -f "file.txt" ]; then
    echo "File ada"
else
    echo "File tidak ditemukan"
fi

# Contoh perulangan
for file in *.log; do
    echo "Memproses: $file"
done
```

Script sederhana seperti ini sudah bisa dipakai untuk hal-hal praktis seperti backup otomatis, pemantauan log, atau mengatur file secara batch.

---

## Dari Sini Mau Lanjut ke Mana

Kalau tujuan kamu adalah cyber security, langkah selanjutnya yang paling masuk akal adalah mulai menginstall dan mencoba distribusi Linux yang memang dirancang untuk keamanan seperti Kali Linux atau Parrot OS di mesin virtual. Di sana kamu bisa mempraktikkan semua yang sudah dipelajari di artikel ini sambil mulai berkenalan dengan tools-tools keamanan yang berjalan di atas dasar command line yang sama.

Kalau arahnya lebih ke pengembangan atau administrasi sistem, mulailah belajar membuat shell script sederhana. Kemampuan menggabungkan perintah-perintah yang sudah kamu pelajari ke dalam sebuah skrip yang bisa dijalankan otomatis adalah keterampilan yang nilainya sangat tinggi di dunia kerja.

Command line itu seperti bahasa. Semakin sering dipakai, semakin lancar. Tidak ada cara yang lebih baik dari langsung mencoba, membuat kesalahan, mencari tahu kenapa salah, lalu mencoba lagi. Satu sesi latihan di terminal hari ini jauh lebih berharga dari membaca sepuluh artikel tanpa pernah membuka terminalnya sama sekali.

---

> **Disclaimer**
>
> Seluruh materi dalam artikel ini ditujukan untuk keperluan belajar yang sah dan bertanggung jawab. Pastikan semua praktik dilakukan di lingkungan yang kamu miliki atau diizinkan untuk digunakan, bukan pada sistem orang lain tanpa izin.
>
> [dsynesia.com](https://www.dsynesia.com/) hadir untuk berbagi pengetahuan seputar teknologi dan cyber security secara bertanggung jawab.
