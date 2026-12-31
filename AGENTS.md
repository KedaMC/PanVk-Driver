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

## Arsitektur renderer di RayLauncher (klarifikasi penting)
- **MC 26.2+ dengan Graphics API Vulkan**: renderer plugin DIABAIKAN — dipakai backend Vulkan native MC.
- **Di bawah MC 26.2 (1.21.11, 26.1.2) dengan GL**: dipakai **Kopper Zink** (plugin `kopper-zink26-plugin.apk` dari `LXK-98/zalith-voxy` v0.1.0) → GL via zink → PanVk.
- "OpenGL" dalam laporan bug = **Graphics API OpenGL** di MC (bukan nama renderer).

## Problem yang diketahui (diperbarui 31 Des 2026)
- Gejala: masuk world, loading **100% lalu loop/tersendat + flicker tanpa henti**; **audio world jalan**; **log MC tanpa error**.
- Terjadi pada (semuanya lewat **indirect draw (MDI) di panvk JM/Bifrost**):
  - **MC 26.2+ vanilla, Graphics API Vulkan** (backend native MC; mensyaratkan `multiDrawIndirect` dst sejak 26.2)
  - **MC 26.2+ vanilla, Graphics API OpenGL** (via Kopper Zink → GL4.3 MDI → PanVk)
  - **MC 26.1.2 + Sodium 0.9.4** (Sodium 0.9 punya renderer Vulkan sendiri: `gpu.device.batch.VKIndirectDrawBatch/VKMultiDrawBatch`)
- TIDAK terjadi pada: 26.1.2 vanilla (direct draw via zink), VulkanMod ≤26.1.2 (renderer sendiri, tanpa MDI).
- **R10 = loop yang sama seperti R11** → bukan regresi R11; jalur indirect JM sudah bermasalah sejak lama.
- Driver sistem (Arm) missing: `VK_KHR_push_descriptor`, `VK_EXT_vertex_attribute_divisor`, `multiDrawIndirect`, `fillModeNonSolid` → itulah alasan PanVk wajib (panvk meng-expose semuanya, deteksi lolos, tapi runtime loop).

## Hasil investigasi log live (31 Des 2026, repro vanilla 26.4.1 Vulkan)
- **panvk BUKAN penyebab utama loop.** Bukti dari `logs/latest.log` + logcat + jar MC 26.4.1:
  - `Using graphics backend Vulkan, using drivers: 1.4.370 panvk Mesa 27.0.0-devel (git-f43437501d)`, device `PanVK-G52 MC2 (ARM)`, `Enabling optional FeatureSet [Calibrated Timestamps]`, `VK_EXT_calibrated_timestamps` aktif.
  - Spawn 100% (10,5 s) → `Keda logged in` → `Keda joined the game` → `Changing view distance to 2, from 10` → render thread resize UBO & Chunk Sections Command Buffer/Instanced → **game benar-benar masuk world & render ~15–27 fps terus** (`BufferQueueProducer VMActivity`), audio hidup, **tanpa error Vulkan / MESA / panvk / gralloc**.
  - Satu-satunya anomali render: `[Render thread/WARN]: Requested post effect does not exist: minecraft:end_of_frame` tepat saat masuk world. Aset `end_of_frame.json` **tidak ada** di jar vanilla (hanya blur/creeper/entity_outline/invert/spider); `GameRenderer` punya `END_OF_FRAME_POST_EFFECT` + `requestedPostEffects/appliedPostEffects/failedPostEffects`.
  - `LoadingOverlay` memakai `isReadyToFadeOut` → `fadeOutStart` → `FADE_OUT_TIME` + `deltaTracker.getRealtimeDeltaTicks()` + `Util.getMillis()` → fade-out tidak pernah selesai → overlay 100% berkedip selamanya sementara world jalan di belakang.
  - MC 26.x memakai mesin render baru **RenderPearl** (backend Vulkan + OpenGL seragam) → menjelaskan Vulkan & OpenGL loop identik. R10 = R11, Sodium 0.9.4 di 26.1.2 juga loop → bukan regresi driver / bukan bug MDI (render distance 2 pun tetap loop, chunk render baik).
- Catatan: `dmesg` diblokir untuk shell (`klogctl: Permission denied`), tapi tidak dibutuhkan karena tidak ada fault GPU.

## Uji pembeda
1. **Resource pack `end_of_frame.json` (SUDAH DIUJI — NEGATIF, 31 Des 2026):** resource pack identity blit (`pack_format 104`, `assets/minecraft/post_effect/end_of_frame.json`) **tidak** menghilangkan loop → warning `Requested post effect does not exist` adalah red herring, bukan gate dismiss overlay.
2. **Patch `test/no-calibrated-timestamps` (SUDAH DIUJI — NEGATIF, 31 Des 2026):** `.KHR_calibrated_timestamps`/`.EXT_calibrated_timestamps = false` (build via `.github/workflows/build-panvk.yml`, artifact `panvk-no-calibrated-timestamps`) **tetap loop**, baik sendiri maupun digabung dengan resource pack → **panvk resmi dibebaskan 100%**. Branch uji JANGAN di-merge ke `main` (simpan sebagai bukti).
3. **Arah perbaikan yang benar**: di sisi **MC 26.x / mod / launcher**, bukan driver. Bytecode `net.minecraft.client.gui.screens.LoadingOverlay` menunjukkan dismiss = `tick()` (cek `fadeOutStart == -1`, `reload` done, `isReadyToFadeOut()` berbasis `Util.getMillis()` wall-clock) → `update()` (`fadeOutAnim()` = `clamp((Util.getMillis()-fadeOutStart)/1000.0f,0,1)` → `minecraft.gui.setOverlay(null)`). Tidak ada jalur GPU/timestamp. Perbaikan praktis: Fabric mod kecil dengan mixin ke `LoadingOverlay` untuk memaksa `setOverlay(null)` saat progress 100%, atau lapor upstream ke RayLauncher/Zalith + Mojang.

## Aturan kerja untuk agen
1. Fokus hanya pada: repo ini, `PanVk-Driver@driver/JimVulkan` (sebagai jalur build `.so`), chipset ini, dan MC 26.4.1 Fabric + Vulkan.
2. **Jangan** mengusulkan solusi Winlator, DHVK, emulator lain, atau perbaikan desktop/generic Vulkan yang tidak relevan dengan MC di Android.
3. **Jangan menyentuh RayLauncher** — pemanggilan `.so` di sana sudah benar.
4. Bandingkan dengan baseline yang sudah jalan (1.21.11 / 26.1.2 + VulkanMod, F3 = 1.4.370) saat mencari regresi.
5. Konfirmasi dulu sebelum commit/push; **jangan force-push**; pertahankan perubahan tetap kecil dan dapat diuji.
