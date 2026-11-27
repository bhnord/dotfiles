# Deadlock Stability Fix (Arch Linux / Hyprland / Intel Iris Xe)

## System Context

- **OS/WM:** Arch Linux + Hyprland (Wayland/XWayland)
- **Hardware:** Intel Raptor Lake-P (Iris Xe Graphics, `i915`), 16 GB Shared RAM

---

## 1. Steam Launch Options

Set in **Deadlock > Properties > General > Launch Options**:

```text
LD_PRELOAD="" SDL_VIDEODRIVER=windows %command% -dx11 -nojoy -no_prewarm_map +fps_max 60 +mat_queue_mode 2
```

- `LD_PRELOAD=""`: Prevents Steam Overlay/Recording preload freezes.
- `SDL_VIDEODRIVER=windows`: Forces Wine/Proton to use its XWayland display bridge instead of crashing on native Wayland variables.
- `-dx11`: Uses DXVK instead of Source 2's unstable native Vulkan backend (`VK_ERROR_DEVICE_LOST`).
- `-nojoy -no_prewarm_map`: Disables controller polling and heavy upfront map pre-loading.
- `+fps_max 60 +mat_queue_mode 2`: Caps GPU load/thermals and enables multi-threaded rendering.

## 2. Steam Settings

- **Steam Overlay:** Disabled (in Deadlock Properties).
- **Steam Game Recording:** Off (`Steam > Settings > Game Recording`).
- **Shader Pre-Caching:** Disabled (`Steam > Settings > Downloads`).
- **Proton Version:** Proton Experimental / GE-Proton.

## 3. Memory & Swap Management (16 GB Shared RAM/VRAM)

Prevents full-system lockups when Iris Xe shared VRAM + game RAM saturates 16 GB:

- **Enabled `systemd-oomd`:**

  ```bash
  sudo systemctl enable --now systemd-oomd.service
  ```

- **Configured `zram-generator`** (`/etc/systemd/zram-generator.conf`):

  ```ini
  [zram0]
  zram-size = ram / 2
  compression-algorithm = zstd
  swap-priority = 100
  ```

  ```bash
  sudo systemctl daemon-reload
  sudo systemctl start systemd-zram-setup@zram0.service
  ```

- **Lowered Swappiness** (`/etc/sysctl.d/99-swappiness.conf`):

  ```bash
  echo "vm.swappiness = 10" | sudo tee /etc/sysctl.d/99-swappiness.conf
  sudo sysctl --system
  ```

## 4. In-Game & Cache Cleanup

- Lowered **Textures**, **Shadows**, and **Effects** to **Low/Off** to reduce shared VRAM usage.
- Cleared corrupted caches when needed:

  ```bash
  rm -rf ~/.local/share/Steam/steamapps/shadercache/1422450
  rm -rf ~/.cache/mesa_shader_cache*
  ```
