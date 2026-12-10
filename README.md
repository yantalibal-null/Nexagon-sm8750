# Nexagon-SM8750: Hardware Reverse Engineering & Hexagon V79 NPU Enablement

**Unlocking and accelerating the disabled Qualcomm Hexagon NPU (CDSP / HTP V79) on Snapdragon 8 Elite (SM8750 / CQ8725S) across Android 15 (GKI 6.6 with kCFI) and Mainline Linux / SteamOS ARM64 — without vendor kernel sources or partition reflashing.**

---

## 🎯 Case Study Overview & Engineering Impact

Many embedded and gaming handhelds powered by Qualcomm industrial/embedded SoCs (such as **Qualcomm Dragonwing Q8 / CQ8725S** in the **AYN Odin 3 Ultra**) ship with the Hexagon NPU appearing completely dead out of the box. Common community consensus claimed the NPU was hardware-fused off (`eFuse`).

Through low-level firmware, Device Tree, and kernel reverse engineering, I proved the silicon is 100% intact and built a complete userspace + kernel runtime stack to unlock it safely:

* **Root Cause Discovery:** Isolated the UEFI/XBL cold-boot software binning mask (`PartialGoods: 0x9040`) that dynamically patches `/soc/remoteproc-cdsp@32300000` to `disabled` in memory, rendering static `dtbo` / `vendor_boot` edits useless.
* **Zero-Flash kCFI Kernel Module:** Engineered an out-of-tree ARM64 kernel module (`enable_cdsp_clean.ko`) compiled on-device with extracted symbol CRCs (`__versions`), `kCFI` type hashes, and safe `.data` FDT pointer patching to initialize all **12 IOMMU compute contexts** at runtime without breaking AVB 2.0.
* **Preventing Fatal KeyMint Bootloops:** Discovered that early-boot spoofing of `ro.soc.manufacturer` breaks hardware-backed Android Keystore/KeyMint decryption on `CQ8725S` (causing an unrecoverable bootloop). Implemented a safe post-boot `sysfs` bind-mount + targeted **Zygisk** app-space injection (`untrusted_app` only) with Safe Subsystem Restart (SSR).
* **Custom Memory Pool & QNN 2.50 Stack:** Built a custom `libggml-htp-v79.so` skeleton (with JZ mempool bypassing stock `dspqueue` bottlenecks) and a multi-context QNN 2.50 runtime daemon for zero-copy DMA-BUF execution.
* **Mainline Linux / SteamOS ARM64 Porting:** Reverse-engineered the Qualcomm Gunyah hypervisor isolation (`vm-bootsys.img`), replaced proprietary `libadsprpc.so` (which segfaults without `/dev/smcinvoke`) with upstream `libfastrpc` + `CONFIG_DMABUF_HEAPS`, and restored native **UFS 4.0 Gear 5** speeds via Multi-Circular Queue (MCQ) DTB injection.

---

## 📊 Verified On-Device Benchmarks (AYN Odin 3 Ultra, 24 GB LPDDR5X)

| Workload / Model | Runtime Backend | Measured Performance |
| :--- | :--- | :--- |
| **Meta-Llama-3.1-8B-Instruct (Q4_0)** | `llama.cpp` + `ggml-hexagon` (V79) | **10.83 tok/s** generation, **179–189 ms** TTFT |
| **Stable Audio (`sa3` Stereo 16.16s)** | ExecuTorch + QNN 2.50 HTP V79 | **~3.54 s** end-to-end (8 diffusion steps) |
| **SDXL (`WAI-Illustrious v16`, 1024×768)** | QNN 2.50 HTP V79 | **36.5 s** on NPU |

---

## 📦 Repository Architecture

* `src/` — Freestanding C & ARM64 assembly source for the `kCFI`-compliant kernel module (`mod.c`, `mod_meta.S`).
* `scripts/` — Post-boot `sysfs` bind-mount, SELinux live policy, and SSR recovery scripts (`enable-cdsp.sh`).
* `prebuilt/` — Precompiled kernel module and overlay helpers.
* `AYN_Odin3_Ultra_Hexagon_NPU_Guide.md` — Full technical writeup covering Android 15 and Linux/SteamOS ARM64 setup.

*(Note: Due to Qualcomm CDSP loader security, running unsigned V79 skeletons requires generating a personal `testsig-<chip_serial>.so` tied to your SoC's `/sys/devices/soc0/serial_number`.)*

---

## 💼 Commercial Inquiries & Consulting / Коммерческая разработка

I specialize in low-level systems engineering, Edge AI optimization, and hardware bring-up on ARM64 / Qualcomm platforms:
* **Edge AI & NPU Acceleration:** Porting and optimizing LLMs, diffusion, audio, and CV models on **Qualcomm Hexagon NPU (QNN / SNPE / ExecuTorch / llama.cpp)**.
* **Kernel & Firmware Reverse Engineering:** Out-of-tree `kCFI` Linux/Android kernel modules, Device Tree bring-up, Gunyah/hypervisor analysis, and zero-copy DMA-BUF pipelines.
* **Custom Systems Development:** High-performance **Rust** & C/C++ inference engines and embedded Linux/Android BSP work.

**Available for B2B consulting, custom porting, and R&D projects:**
* **Telegram:** [@YanGrozny](https://t.me)
* **Email:** `yantalibal@gmail.com` / `yangroza1@gmail.com`
* **Boosty (R&D Support & Bundles):** [boosty.to/yantalibal](https://boosty.to/yantalibal)
