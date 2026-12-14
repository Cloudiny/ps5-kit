# ps5-kit — Shared Open-Source PS5 Homebrew SDK

Centralized release repository for the open-source PlayStation 5 cross-compilation toolchain (**`ps5-kit`**) shared across all [Cloudiny PS5 Static Recompilation](https://cloudiny.github.io) ports (`AArch64 → x86_64-sie-ps5`, Mesa RADV Vulkan 1.4 `NAVI21`).

> [!IMPORTANT]
> **100% Open-Source Homebrew Toolchain — Zero Proprietary Sony SDK Files.**
> Built exclusively from `ps5-payload-dev/sdk`, `pacbrew-repo`, `mihawk-99/PS5_PayloadSDK`, `PS5_Vulkan`, `PS5_Mesa` (RADV), and upstream LLVM/Clang.

---

## Install `ps5-kit-v1` (Linux)

All Cloudiny PS5 Desktop Builders (**Linux AppImage**) auto-detect `~/ps5-kit` automatically — install it **once** and share it across every port:

> [!NOTE]
> Extract **without** `--strip-components=1` — `ps5-kit-v1.tar.zst` contains `kit/`, `tools/`, and `ref/` directly at the archive root.

```bash
mkdir -p ~/ps5-kit
curl -L -o ps5-kit-v1.tar.zst \
  https://github.com/Cloudiny/ps5-kit/releases/download/ps5-kit-v1/ps5-kit-v1.tar.zst
curl -L -o ps5-kit-v1.tar.zst.sha256 \
  https://github.com/Cloudiny/ps5-kit/releases/download/ps5-kit-v1/ps5-kit-v1.tar.zst.sha256
sha256sum -c ps5-kit-v1.tar.zst.sha256
tar --zstd -xf ps5-kit-v1.tar.zst -C ~/ps5-kit
ls ~/ps5-kit   # Expected: kit/  ref/  tools/
```

### Expected Layout
- `kit/kit.json`
- `kit/lib/libvulkan_radeon.ps5.a`
- `kit/sdk/target/lib/libps5platform.a`
- `tools/bin/{clang, ld.lld, llvm-nm, ps5-native-tool}`

### SHA-256 Checksum (`ps5-kit-v1.tar.zst`)
```text
57f1c2a98b915eae28435387452bb91979a6b14847ffc9cc42a94903a4596081  ps5-kit-v1.tar.zst
```

---

## Upstream Attribution & Licenses

- `ps5-payload-dev/sdk` & `mihawk-99/PS5_PayloadSDK`
- `PS5_Vulkan` & `PS5_Mesa` (Mesa RADV `NAVI21`)
- LLVM / Clang / LLD (Apache-2.0 with LLVM Exception)
- `pacbrew-repo`
