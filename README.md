# Arsip konfigurasi ROS 2 robot NEVO

Folder ini berisi **salinan konfigurasi robot fisik dari snapshot lokal** `nevo_snapshot1/src`, bukan konfigurasi Gazebo/SIL. Snapshot adalah baseline yang tersedia di laptop; kesesuaiannya dengan source dan parameter yang berjalan pada robot saat uji 19 Desember 2026 **belum diverifikasi**. Koneksi SSH ke `nevo@100.97.66.3` tidak berhasil pada saat arsip ini disiapkan. Jangan menyebut arsip ini sebagai dump robot saat uji sampai diverifikasi.

## Isi

- `config_snapshot/nevo_bot/config`: konfigurasi navigasi/Nav2, costmap termasuk STVL, EKF, filter LiDAR, mux, mapping, dan parameter lain sesuai snapshot.
- `config_snapshot/nevo_bot/launch` dan `description`: launch robot dan deskripsi/TF snapshot.
- `config_snapshot/nevo_ws_bridge`: konfigurasi dan launch jembatan web snapshot.
- `config_snapshot/nevo_diagnostic_node`: konfigurasi diagnostik snapshot.
- `config_snapshot/nevo_msgs`: definisi custom message dan metadata paket dari snapshot.

Ini arsip konfigurasi untuk ditinjau; **bukan workspace lengkap yang bisa langsung di-build atau di-deploy**. Implementasi paket, dependensi, mesh, peta dan waypoint tidak seluruhnya disertakan. `nevo_msgs` di sini juga belum disertai `CMakeLists.txt`. Peta TULT dan waypoint pengujian fisik tidak tersedia dalam snapshot yang dikonfirmasi. Tidak ada jaminan parameter dari file sama dengan parameter runtime: launch, parameter overrides, peta aktif dan versi source perlu dicocokkan dengan robot.

## Mencocokkan dengan robot

Saat robot dapat diakses, bandingkan file pada source dan file install aktual, argumen launch, distro ROS, serta parameter node yang aktif secara read-only. Jika ingin mencatat dump, periksa dengan operator robot yang aman untuk dibaca, misalnya `ros2 param dump /local_costmap/local_costmap`; dump dapat berisi alamat atau informasi sensitif, periksa sebelum memasukkannya ke Git. Jangan menyalin atau meng-commit `.env`, token, password, kunci privat, kredensial, hasil rekaman sensor, atau data pasien. Jangan mengganti source/install robot atau menjalankan launch hardware hanya untuk memverifikasi repositori.

File konfigurasi ini berasal dari baseline robot fisik dan sejumlah launch dapat mengaktifkan driver motor, docking atau perangkat keras lainnya. **Jangan menjalankannya pada robot tanpa peninjauan dan prosedur keselamatan yang sesuai.**

## Git

Repo lokal dibuat pada branch `integration/robot-config`, tanpa remote dan tanpa commit. Tinjau perubahan dan pastikan Anda memiliki hak untuk membagikan source serta peta robot sebelum mengunggah ke repo privat atau publik. Pemeriksaan pola kredensial otomatis tidak menjamin semua rahasia terdeteksi.

```bash
cd ~/nevo_robot_konfigurasi_ros2
git status --short
git add .
git diff --cached --stat
git diff --cached
git commit -m "Archive NEVO physical robot ROS 2 configuration snapshot"
git remote add origin URL_REPOSITORY_ANDA
git push -u origin integration/robot-config
```
