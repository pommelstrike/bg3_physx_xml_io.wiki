# 📦 Installation & Preferences

## Installing the Addon

1. Open Blender
2. Go to **Edit → Preferences → Add-ons**
3. Click **Install…** and select the addon zip file
4. Enable the checkbox: **Import-Export: pommelstrike BG3 Physics**
5. You should now see **POM Collision** and **POM Chain** tabs in the 3D viewport sidebar (press **N** to open)

---

## Addon Preferences

Go to **Edit → Preferences → Add-ons** and search for "pommelstrike". Click the arrow to expand the settings:

### pomphysicstool.exe Path

- **What it is:** Path to the `pomphysicstool.exe` command-line tool
- **Why you need it:** This tool converts XML files into the `.bin` binary files that BG3 actually loads
- **How to set it:** Click the folder icon and browse to `pomphysicstool.exe` on your computer
- **What happens if you don't set it:** You can still export XML files, but you won't get `.bin` output. The addon will show "XML exported (no cook exe)"

### Verbose Debug Logging

- **What it is:** A toggle that prints detailed operation info to Blender's System Console
- **How to see the output:** Open **Window → Toggle System Console**
- **When to enable it:** Turn this on if something goes wrong during import/export and you need to see what's happening
- **Default:** Off

---

## Verifying the Installation

After installing, check that everything is working:

1. Press **N** in the 3D viewport — you should see **POM Collision** and **POM Chain** tabs in the sidebar
2. Open **File → Import** — you should see:
   - `BG3 Collision XML — BLD_*.xml`
   - `BG3 Spring XML — HAIR_*_Spring[_Base].xml`
3. Open **File → Export** — you should see:
   - `BG3 Collision XML — BLD_*.xml`
   - `BG3 Spring XML — HAIR_*_Spring[_Base].xml`

---

## Uninstalling

1. Go to **Edit → Preferences → Add-ons**
2. Find **Import-Export: pommelstrike BG3 Physics**
3. Expand it and click **Remove**
