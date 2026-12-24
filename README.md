# FCLDriverPlugin

A custom Vulkan driver plugin template for FoldCraftLauncher (FCL). Package a driver's `.so` files into an APK using this template, install it, and select the driver in FCL under **Version Settings → Driver**.

## Plugin contract

FCL identifies driver plugins through metadata in the plugin APK's manifest:

| Metadata | Description | Example | Default |
|---|---|---|---|
| `fclPlugin` | Must be set to `true`. | `true` | Required |
| `driver` | Driver name displayed in the launcher. | `Turnip 24.3.2`, `PanVK 26.3` | Required |
| `driver_lib` | Driver library filename. The file must exist in the APK's `jniLibs` directory. | `libvulkan_freedreno.so`, `libvulkan_panfrost.so` | `libvulkan_freedreno.so` |
| `driver_gpu` | GPU family targeted by the driver: `adreno`, `mali`, or `any`. | Use `mali` for panvk. | `adreno` |

All values are configured through `manifestPlaceholders` in `app/build.gradle.kts`. The template comes with Turnip example values and can be built out of the box.

## Building a driver plugin

1. **Add the driver libraries**

   Place the driver's `.so` file in `app/src/main/jniLibs/arm64-v8a/`, along with any other `.so` files it depends on.

   - Turnip (Adreno): `libvulkan_freedreno.so`
   - panvk (Mali): **`libvulkan_panfrost.so`**. Mesa's panvk ICD uses the `panfrost` library name, not `libvulkan_panvk.so`.

2. **Edit `app/build.gradle.kts`**

   ```kotlin
   // App name
   resValue("string","app_name","PanVK 26.3")
   // Package name suffix (must be unique for each driver so multiple plugins can coexist)
   applicationIdSuffix = ".panvk263"

   manifestPlaceholders["driver"] = "PanVK 26.3"
   manifestPlaceholders["driverLib"] = "libvulkan_panfrost.so"
   manifestPlaceholders["driverGpu"] = "mali"
   ```

3. **Build and install**

   ```bash
   ./gradlew assembleRelease
   ```

   Install the generated APK, then select the driver in FCL under **Version Settings → Driver**.

## How FCL loads the driver

- FCL passes the plugin's extracted native library directory to the game process through `DRIVER_PATH`. A linker hook intercepts the Vulkan loader's `android_dlopen_ext` call and loads the driver library specified by `driver_lib` from that directory.
- The custom driver path is enabled only when the device's GPU family matches `driver_gpu`. Otherwise, FCL falls back to the system driver.
- Before launch, the **Detect Vulkan** check evaluates support for each Minecraft version based on the versions, extensions, and features actually enumerated. If driver initialization fails, FCL automatically falls back to the system driver and displays a notification.
- `driver_lib` and `driver_gpu` require an FCL version that supports generic custom driver loading. Older versions that only bundle Turnip ignore these two keys.

## References

- Turnip builds: [K11MCH1/AdrenoToolsDrivers](https://github.com/K11MCH1/AdrenoToolsDrivers)
- panvk (Mali, kbase kernel): [zenithblue-oss/panvk-kbase-android](https://github.com/zenithblue-oss/panvk-kbase-android), [FristOneRR-Panvk-Driver](https://github.com/FristOneRR/FristOneRR-Panvk-Driver)

  Upstream Mesa panvk supports only the mainline panfrost/panthor kernel drivers. Production Mali devices use `mali_kbase`, so use one of the kbase port builds linked above.

- Related issues: [FoldCraftLauncher #1614](https://github.com/FCL-Team/FoldCraftLauncher/issues/1614), [#1937](https://github.com/FCL-Team/FoldCraftLauncher/issues/1937)
