# 🏠 pommelstrike BG3 Physics — User Guide

> A Blender addon for importing, editing, and exporting **Baldur's Gate 3** physics files — collision bodies and spring chains (hair, cloth).

---

## What This Addon Does

| Feature | File Type | What You Can Do |
|---------|-----------|-----------------|
| **Collision Physics** | `BLD_*.xml` / `.bin` | (BEST USED WHEN YOU HAVE PROPERTY CLEAN TOPOLOGY! DOODOO MESH = DOODOO Collision!)Create and edit collision bodies (boxes, capsules, spheres, convex hulls, triangle meshes) for level geometry and props |
| **Spring Chain Physics** (NOT FULLY TESTED) DO NOT RECOMMEND TO USE!| `HAIR_*_Spring*.xml` / `.bin` | Create and edit hair/cloth physics chains made of connected segments with spring joints |

---

## Where to Find Everything

| Location in Blender | What's There |
|---------------------|-------------|
| **Edit → Preferences → Add-ons → pommelstrike BG3 Physics** | Set `pomphysicstool.exe` path, toggle debug logging |
| **File → Import** | Import collision XML or spring XML |
| **File → Export** | Export collision XML or spring XML |
| **3D Viewport → Sidebar (N key) → POM Collision** | Generate colliders, tweak properties, export |
| **3D Viewport → Sidebar (N key) → POM Chain** | Build spring chains, edit segments & joints, export |

---

## Quick Start

1. **Install** the addon — see [Installation & Preferences](Installation-and-Preferences)
2. **Set `pomphysicstool.exe`** in addon preferences (needed for cooking `.bin` files)
3. Open the **POM Collision** or **POM Chain** sidebar tab (press **N** in the 3D viewport)
4. Import an existing XML, or create new objects from scratch
5. Edit properties in the sidebar
6. Export via the sidebar or **File → Export**

---

## Pages

- **[Installation & Preferences](Installation-and-Preferences)** — How to install and configure the addon
- **[POM Collision Tab](POM-Collision-Tab)** — Step-by-step guide to the collision sidebar
- **[POM Chain Tab](POM-Chain-Tab)** — Step-by-step guide to the spring chain sidebar
- **[Import & Export via File Menu](Import-Export-File-Menu)** — Using File → Import/Export

---

## File Naming Rules

| Type | Must Start With | Example |
|------|----------------|---------|
| Collision | `BLD_` | `BLD_Gondian_Pump_A.xml` |
| Spring | `HAIR_` | `HAIR_HUM_M_Wavy_Short_E_Spring.xml` |
| Spring Base | `HAIR_` | `HAIR_HUM_M_Wavy_Short_E_Spring_Base.xml` |

The addon will warn you if your filename doesn't match the expected pattern.

---

## Requirements

- **Blender 4.1 or newer**
- **Windows** (BG3 modding tools are Windows-only)
- **pomphysicstool.exe** — optional, needed only for cooking `.bin` output files
