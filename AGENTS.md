# AGENTS.md — Konteks PanVK / JimVulkan untuk Minecraft Java

## Repo & hubungan antar komponen
- **Repo ini (`KedaMC/mali-panvk`)** adalah fork dari **`JimVulkan/mali-panvk`**: port **Mesa 27.0.0-devel PanVK** untuk GPU Arm Mali di Android stock (kbase, `/dev/mali0`, tanpa root/kernel kustom). Ini adalah **sumber kode driver**, bukan APK wrapper.
- Hasil build `.so` (**`libvulkan_panfrost.so`**) dibungkus menjadi plugin driver di **`KedaMC/PanVk-Driver`, branch `driver/JimVulkan`** (template `FCLDriverPlugin`: `fclPlugin=true`, `driverGpu=mali`, `driverLib=libvulkan_panfrost.so`, `app/src/main/jniLibs/arm64-v8a/`; rilis terakhir `PanVk JimVulkan R11`).
- **RayLauncher** memilih plugin driver tersebut agar `.so` PanVk di-load saat menjalankan **Minecraft Java Edition di Android**. Eksekusi `.so` di RayLauncher sudah berjalan baik — **jangan ubah/fokus ke sisi RayLauncher**.

## Perangkat & baseline terverifikasi
- Perangkat: **Redmi 12 (`23053RN02A`)**, **MediaTek Helio G88 (`MT6769V/CZ`)**, **Mali-G52 MC2** (Bifrost, kbase), **8 GB RAM**, Android 15 / HyperOS 2.0, `arm64-v8a`.
- Driver ini dipilih karena kompatibilitasnya paling baik untuk chipset ini, terutama dengan **mod Vulkan**.
- **Tidak dipakai di Winlator** atau emulator/container sejenisnya.
- Deteksi Vulkan di **F3 Minecraft = 1.4.370** (sesuai README: Vulkan 1.4 pada Bifrost/G52).
- Teruji tanpa glitch:
  - **MC 1.21.11 Fabric + VulkanMod**
  - **MC 26.1.2 Fabric + VulkanMod**

## Tujuan
- PanVK (JimVulkan) dapat menjalankan **MC 26.4.1 Fabric** dengan **Graphics API Vulkan** tanpa glitch maupun error.
- **Buang semua hal yang tidak berkaitan dengan MC** (DHVK, DXVK/zink/D3D, Winlator, target GPU lain, dll.). Fokus murni pada **chipset ini + optimasi Minecraft**.

## Problem yang diketahui
- Pada **MC 26.4.1 Fabric tanpa mod**, baik **Vulkan** maupun **OpenGL**, saat masuk world loading mencapai **100% lalu loop/tersendat + flicker tanpa henti** di 100%.
- **Audio world tetap berjalan**; **tidak ada error di log MC** (log tampak normal), namun game tidak lanjut.
- Karena OpenGL juga terdampak, jangan berasumsi ini murni bug Vulkan/ICD; periksa juga jalur presentasi/gralloc (AFBC MediaTek), disk shader cache, sinkronisasi frame/render loop, dan perbedaan antara 26.4.1 vs 1.21.11/26.1.2.

## Aturan kerja untuk agen
1. Fokus hanya pada: repo ini, `PanVk-Driver@driver/JimVulkan` (sebagai jalur build `.so`), chipset ini, dan MC 26.4.1 Fabric + Vulkan.
2. **Jangan** mengusulkan solusi Winlator, DHVK, emulator lain, atau perbaikan desktop/generic Vulkan yang tidak relevan dengan MC di Android.
3. **Jangan menyentuh RayLauncher** — pemanggilan `.so` di sana sudah benar.
4. Bandingkan dengan baseline yang sudah jalan (1.21.11 / 26.1.2 + VulkanMod, F3 = 1.4.370) saat mencari regresi.
5. Konfirmasi dulu sebelum commit/push; **jangan force-push**; pertahankan perubahan tetap kecil dan dapat diuji.
