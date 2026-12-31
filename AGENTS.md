# Konteks: JimVulkan / PanVk untuk Minecraft Java di RayLauncher

## Identitas & tujuan penggunaan
- **JimVulkan** adalah custom driver **PanVk** (Mesa panvk, `libvulkan_panfrost.so`) dengan kompatibilitas paling baik untuk chipset perangkat ini: **MediaTek Helio G88 (MT6769V/CZ, Mali-G52 MC2)** di Redmi 12 (`23053RN02A`).
- Driver ini **TIDAK dipakai di Winlator atau emulator/container sejenisnya**. Penggunaannya **khusus di RayLauncher** untuk bermain **Minecraft Java Edition di Android**.
- Cara kerja: file `.so` PanVk dibungkus menjadi plugin driver memakai repo **`KedaMC/PanVk-Driver`, branch `driver/JimVulkan`** (template `FCLDriverPlugin`: `fclPlugin=true`, `driverGpu=mali`, `driverLib=libvulkan_panfrost.so`, `.so` di `app/src/main/jniLibs/arm64-v8a/`). Di **RayLauncher**, driver tersebut dipilih agar `.so` PanVk di-load saat game berjalan.
- Kompatibilitas sangat baik saat memakai **mod Vulkan** (VulkanMod).

## Baseline yang sudah terverifikasi
- Deteksi Vulkan di **F3 Minecraft = 1.4.370**.
- Teruji tanpa glitch pada:
  - **MC 1.21.11 Fabric + VulkanMod**
  - **MC 26.1.2 Fabric + VulkanMod**

## Tujuan akhir
- PanVk (JimVulkan) bisa berjalan di **MC 26.4.1 Fabric** dengan **Graphics API = Vulkan**, **tanpa glitch maupun error**.
- **Buang semua hal yang tidak berhubungan dengan MC** — misalnya DHVK atau driver/API lain yang serupa. Fokus **murni untuk chipset ini** dengan optimasi yang ditargetkan khusus pada Minecraft.

## Problem yang diketahui (baseline bug)
- Pada **MC 26.4.1 Fabric tanpa mod**, baik dengan **Vulkan** maupun **OpenGL**:
  - Saat masuk ke world, loading mencapai **100% lalu loop/macet di situ secara berulang** — Minecraft tersendat-sendat / **flicker tanpa henti** di 100%.
  - **Suara world tetap berjalan normal**.
  - **Tidak ada log error MC**; log terlihat normal seluruhnya, tetapi game sendiri tidak lanjut.
- Artinya gejala ini bukan crash/exception biasa: arah investigasi lebih ke presentation/swapchain, sinkronisasi frame/render loop, driver init/ICD reload, atau interaksi RayLauncher ↔ driver saat transisi ke world, bukan sekadar error stack trace.

## Aturan kerja untuk agen
1. Fokus **hanya** pada: chipset ini, PanVk JimVulkan, `PanVk-Driver@driver/JimVulkan`, RayLauncher, dan Minecraft Java (khususnya 26.4.1 Fabric + Vulkan).
2. **Jangan** mengusulkan solusi Winlator, DHVK, emulator lain, atau perbaikan Vulkan generik desktop yang tidak relevan dengan MC di Android.
3. Saat membandingkan, pakai baseline yang sudah jalan (1.21.11 / 26.1.2 + VulkanMod, F3 = 1.4.370) untuk mencari perbedaan dengan 26.4.1.
4. Periksa juga sisi RayLauncher (pemilihan driver, `DRIVER_PATH`, `driver_lib`, fallback ke system driver) dan konfigurasi manifest plugin sebelum menyalahkan `.so` driver.
5. Konfirmasi dulu sebelum commit/push ke branch mana pun; jangan force-push.
