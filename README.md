# Running Ubuntu MATE on Ubuntu Server (Raspberry Pi 5) for RViz & Gazebo

## Step-by-Step Setup

### Step 1 — Update and Install GPU Packages
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install ubuntu-desktop-raspi xserver-xorg-video-all mesa-utils
```
- `ubuntu-desktop-raspi` → Brings in Pi-specific graphics stack  
- `xserver-xorg-video-all` → Ensures all video drivers are installed  
- `mesa-utils` → Provides tools like `glxinfo` and `glxgears` to test OpenGL  

---

### Step 2 — Install MATE Desktop
Install a minimal version to avoid unnecessary apps:
```bash
sudo apt install mate-desktop-environment-core lightdm
```
When prompted, choose **lightdm** as the default display manager.

---

### Step 3 — Keep CLI as Default Boot
Prevent MATE from loading automatically at boot:
```bash
sudo systemctl set-default multi-user.target
```

---

### Step 4 — Start MATE When Needed
When you need RViz or Gazebo:
```bash
sudo systemctl start lightdm
```

---

### Step 5 — Stop MATE When Done
When you’re finished:
```bash
sudo systemctl stop lightdm
```

---

### Step 6 — Enable Pi 5 KMS GPU Driver
Edit the config file:
```bash
sudo nano /boot/firmware/config.txt
```
Add at the bottom:
```ini
[all]
dtoverlay=vc4-kms-v3d
max_framebuffers=2
```
Save and reboot:
```bash
sudo reboot
```

---

### Step 7 — Test GPU Acceleration
Inside MATE, run:
```bash
glxinfo | grep "OpenGL renderer"
```

Expected output:
```
OpenGL renderer string: V3D 4.2
```

If you see `llvmpipe`, it means the system is using CPU rendering, which is not suitable for RViz/Gazebo.

---

✅ With this setup, you’ll have a **lightweight Ubuntu Server** that runs in **CLI mode by default**, but can switch to **MATE GUI with GPU acceleration** when you need it for simulations.
