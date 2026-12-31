# AGENTS.md — Konteks PanVK / JimVulkan / Loop MC 26.4.1 (update 31 Des 2026)

## Perangkat, akun & akses
- **HP:** Redmi 12 (`23053RN02A`), **MediaTek Helio G88 (`MT6769V/CZ`)**, **Mali-G52 MC2 (Bifrost, kbase)**, 8 GB RAM, Android 15 / HyperOS 2.0, `arm64-v8a`.
- **GitHub:** `gh` OAuth login sebagai **KedaMC** (`~/.config/gh/hosts.yml`, token auto-refresh ~6 bulan). Tidak perlu PAT di chat.
- **Shizuku:** `rish -c "..."` → `uid=2000(shell)`. Sering timeout karena HyperOS memfreeze Shizuku setelah beberapa menit/terkunci; **buka app Shizuku tepat sebelum menjalankan `rish`**. `dmesg` diblokir untuk shell (`klogctl: Permission denied`).
- **Launcher:** RayLauncher `com.ray.launcher.lite` 2.9.3 Ray Hotfix (fork ZalithLauncher2). Log game: `/storage/emulated/0/Android/data/com.ray.launcher.lite/files/.minecraft/versions/<versi>/logs/latest.log`; log launcher: `.../files/logs/log_<ts>_main.log`; logcat: `rish -c "logcat -d -v time > /storage/emulated/0/oc_logcat.txt"` lalu baca dari sandbox & bersihkan.

## Arsitektur driver & baseline yang jalan
- **`KedaMC/mali-panvk`** = fork dari **`JimVulkan/mali-panvk`** (sumber kode Mesa 27.0.0-devel PanVK, kbase, Vulkan 1.4.370). `JimVulkan` itu **owner**, bukan nama repo.
- Rilis **R11 = `mali-panvk-27.0.0-devel-r11.zip`** (commit `f434375`, 16 Des), dibangun dari `main` fork. `.so` (`libvulkan_panfrost.so`) dibungkus plugin di **`KedaMC/PanVk-Driver@driver/JimVulkan`** (template FCLDriverPlugin: `fclPlugin=true`, `driverGpu=mali`, `driverLib=libvulkan_panfrost.so`, rilis `PanVk JimVulkan R11`).
- Di RayLauncher, driver dimuat via plugin `com.mio.plugin.renderer.panvkjimvulkan` (`DRIVER_PATH`, `DRIVER_GPU=mali`, linker hook). **Jangan ubah/fokus ke RayLauncher** — pemanggilan `.so` sudah benar.
- **Jalan tanpa glitch:** MC 1.21.11 Fabric + VulkanMod, MC 26.1.2 Fabric + VulkanMod; F3 Vulkan = 1.4.370. Driver sistem (Arm) missing `VK_KHR_push_descriptor`, `VK_EXT_vertex_attribute_divisor`, `multiDrawIndirect`, `fillModeNonSolid` → itulah alasan PanVk wajib.
- **Renderer di bawah MC 26.2:** Kopper Zink (`LXK-98/zalith-voxy`, `kopper-zink26-plugin.apk`) → GL via zink → PanVk. **MC 26.2+ API Vulkan:** renderer plugin diabaikan, dipakai backend Vulkan native MC (mesin **RenderPearl**, backend Vulkan & OpenGL seragam).

## Problem utama (belum terselesaikan)
- **MC 26.4.1 Fabric vanilla (tanpa mod)** dengan Graphics API Vulkan (dan OpenGL juga), serta **MC 26+ lain**, dan **MC 26.1.2 + Sodium 0.9.4**: masuk world → loading **100% → loop/flicker/tersendat tanpa henti**, audio world jalan, **tidak ada error di log MC**.
- R10 = loop sama dengan R11 → bukan regresi R11. VulkanMod ≤26.1.2 & 26.1.2 vanilla tidak loop.
- `options.txt` 26.4.1: `preferredGraphicsBackend:"vulkan"`, `enableVsync:false`, `maxFps:260`, `renderDistance:2`, `simulationDistance:5`.

## Bukti log live (31 Des 2026, repro vanilla 26.4.1 Vulkan, 12:33–12:35 WIB)
- `Using graphics backend Vulkan, using drivers: 1.4.370 panvk Mesa 27.0.0-devel (git-f43437501d)`, device `PanVK-G52 MC2 (ARM)`, `Enabling optional FeatureSet [Calibrated Timestamps]`, `VK_EXT_calibrated_timestamps` aktif.
- 12:35:28 `Preparing spawn area: 100%` (10,5 s) → 12:35:31 `Keda logged in` → 12:35:32 `Keda joined the game` → 12:35:33 view distance 10→2 → render thread resize Dynamic Transforms UBO & Chunk Sections Command Buffer/Instanced → **world benar-benar masuk & render ~15–27 fps terus** (`BufferQueueProducer VMActivity`), audio aktif.
- **Tidak ada** error Vulkan / MESA / panvk / gralloc, tidak ada GPU hang/crash. Satu-satunya warning render: `Requested post effect does not exist: minecraft:end_of_frame`.
- Kesimpulan: **game sudah di dalam world; yang macet adalah state-machine `LoadingOverlay` sehingga tidak pernah dismiss** (flicker 100% di atas world yang jalan).

## ⛔ Jalur yang SUDAH DIBUKTIKAN NEGATIF (JANGAN DIULANG)
1. **MDI / tiler heap / acquire fence / frame pacer / timestamp query di panvk** — dibebaskan. Bytecode `LoadingOverlay` menunjukkan dismissal murni Java wall-clock `Util.getMillis()`, bukan GPU.
2. **Resource pack `end_of_frame.json`** (identity blit, `pack_format 104`, di `Download/end_of_frame_fix.zip`): **tetap loop** → warning `end_of_frame` = red herring.
3. **Patch panvk non-calibrated-timestamps** (`.KHR_calibrated_timestamps=false`, `.EXT_calibrated_timestamps=false` di `panvk_vX_physical_device.c` baris 53 & 154): **tetap loop**, sendiri maupun digabung resource pack → **panvk resmi dibebaskan 100%**. Branch `test/no-calibrated-timestamps` jangan di-merge ke `main`.
4. **Fabric mod `LoopFix`** (mixin `LoadingOverlay.fadeOutAnim()` return 1.0f + `update()` force `setOverlay(null)` saat `fadeOutStart > -1 && currentProgress >= 1.0f`): **load bersih tanpa crash, tapi loop tetap terjadi** → artinya bukan animasi fade yang macet; kemungkinan **`tick()` tidak pernah menetapkan `fadeOutStart`** (gate `reload` / `isReadyToFadeOut()` gagal) **atau overlay di-recreate berulang**.

## 🎯 Arah investigasi berikutnya (belum dikerjakan)
- Bongkar/uji **`LoadingOverlay.tick()`** (bytecode: cek `fadeOutStart == -1` → `reload` done → `isReadyToFadeOut()` → `onFinish` + `fadeOutStart = Util.getMillis()`). Peluang terbesar: `ReloadInstance` / future reload tidak pernah `isDone()`, atau `fadeIn`/`fadeInStart` tidak memenuhi `isReadyToFadeOut()`.
- Mod diagnostik / mixin baru: inject `LoadingOverlay.tick()` RETURN untuk memaksa `fadeOutStart` + `onFinish` saat `currentProgress >= 1.0f && minecraft.level != null`, atau hook `Gui.setOverlay` untuk mencatat apakah `LoadingOverlay` dipasang ulang tiap frame.
- Cek upstream ZalithLauncher2 / RayLauncher issues untuk 26.4 loading screen stuck + SDL android video driver (`Couldn't leave fullscreen: That operation is not supported` di log).
- Jar MC 26.4.1 **tidak di-obfuscate** (Mojang names) → bisa dibaca langsung dari `/storage/emulated/0/Android/data/com.ray.launcher.lite/files/.minecraft/versions/26.4.1 Fabric 0.20.1/26.4.1 Fabric 0.20.1.jar`. Parser bytecode sederhana pernah dipakai: `classdump.py` di `$PREFIX/tmp/opencode/` (bisa ditulis ulang bila TMPDIR bersih).

## State repo & workflow CI
- **`KedaMC/mali-panvk`**:
  - `main` = bersih + `AGENTS.md` tersinkron.
  - `test/no-calibrated-timestamps` = patch timestamp + `.github/workflows/build-panvk.yml` (worked: LLVM major otomatis dari `apt-cache search '^libllvmspirvlib-[0-9]+-dev$'` + versioned `clang/llvm/libclc/libllvmspirvlib` + `ln -sf llvm-config`, **tanpa** `android-actions/setup-android` karena paket `tools` deprecated — pakai NDK preinstall runner, **`meson>=1.4.0` via pip** karena apt Ubuntu 24.04 kasih 1.3.2). Artifact `panvk-no-calibrated-timestamps`.
  - `LoopFix` = mod `LoopFix` (`LoopFix.jar`, artifact `LoopFix`), compile via `bash LoopFix/build.sh` (JDK 25, `javac` terhadap stub compile-only di `LoopFix/stubs/` yang **tidak** ikut ke jar). **Catatan penting untuk Mixin:** `@Mixin` stub harus `@Retention(CLASS)` (bukan RUNTIME); `minVersion` di `loopfix.mixins.json` = `"0.8.7"`; class entrypoint `com.keda.loopfix.LoopFix` tidak boleh satu package dengan mixin → mixin di `com.keda.loopfix.mixin`. Workflow: `.github/workflows/build-loopfix.yml`.
- **`KedaMC/PanVk-Driver@driver/JimVulkan`**: `AGENTS.md` tersinkron.
- Aturan kerja: konfirmasi dulu sebelum commit/push ke `main`; jangan force-push; balas Bahasa Indonesia, ringkas.
