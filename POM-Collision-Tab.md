# 💥 POM Collision Tab

The **POM Collision** tab in the 3D viewport sidebar is where you create, configure, and export collision bodies for BG3.

> Press **N** in the 3D viewport to open the sidebar, then click the **POM Collision** tab.

---

## Generate Collider Section

This section lets you create new collision shapes from your existing meshes.

### How to Generate a Collider

1. **Select one or more mesh objects** in the viewport
2. Click **Generate Collider** button
3. A dialog pops up — choose your settings:
4. Click **OK**

The collider is created in a dedicated **"POM Collision"** collection and displayed as a cyan wireframe.

### Dialog Options

| Option | Choices | What It Does |
|--------|---------|-------------|
| **Shape** | Convex / Box / Capsule / Sphere | The type of collision shape to create |
| **Actor Type** | RigidStatic / RigidDynamic | Static = immovable, Dynamic = simulated physics |
| **Match Mesh Size** | Checkbox | Automatically fit the collider dimensions to your selection's bounding box |
| **Vertices to Sample** | 4–4000 (Convex only) | How many vertices to use when building a convex hull |

### Shape Types Explained

| Shape | Best For | How It's Built |
|-------|----------|---------------|
| **Convex** | Complex objects that need a tight-ish hull | Samples vertices from your mesh, then wraps them in a convex hull |
| **Box** | Simple rectangular shapes | Creates a box sized to your selection's bounding box |
| **Capsule** | Cylindrical/rounded shapes like limbs | Creates a capsule (sphere + cylinder) fitted to the bounding box |
| **Sphere** | Round objects | Creates a sphere fitted to the bounding box |

### Set Collider Display

Click **Set Collider Display** to apply the cyan wireframe display style to any selected mesh objects. Useful if you imported or created objects manually and want them to look like colliders.

---

## Actor Section

Select a collider mesh to see its actor properties.

| Setting | What It Does |
|---------|-------------|
| **Name** | The actor name written to the XML. Leave blank to use the Blender object name |
| **Type** | `RigidStatic` (immovable wall/floor) or `RigidDynamic` (physics-simulated prop) |

---

## Geometry Section

Select a collider mesh to see and adjust its shape settings.

### Shape Dropdown

| Shape | Settings Available |
|-------|-------------------|
| **ConvexMesh** | ☑ Force Convex Hull — re-computes the hull on export. Also shows a **Count Islands / Shapes** button to preview how many separate shapes will be exported |
| **Box** | Half X, Half Y, Half Z — the half-extents of the box. Click **Auto from Bounding Box** to fill these from the object's current dimensions |
| **Capsule** | Radius, Half Height. Click **Auto from Bounding Box** to auto-fill |
| **Sphere** | Radius. Click **Auto from Bounding Box** to auto-fill |
| **TriangleMesh** | No extra settings — exports the triangulated mesh as-is |

### Contact Settings (all shapes)

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Contact Offset** | `0.02` | "Skin" thickness for collision detection — larger values detect collisions earlier |
| **Rest Offset** | `0.0` | Distance at which objects rest against each other |

---

## Material Section

> This section is collapsed by default — click to expand.

These settings control the surface physics for **all actors** in the export (shared material).

| Setting | Default | Range | What It Does |
|---------|---------|-------|-------------|
| **Static Friction** | `1.0` | 0–10 | How "sticky" the surface is when objects are sitting still |
| **Dynamic Friction** | `1.0` | 0–10 | How much the surface resists sliding |
| **Restitution** | `0.0` | 0–1 | Bounciness. 0 = no bounce, 1 = full bounce |

---

## Dynamics Section

> Only visible when the selected object's Actor Type is **RigidDynamic**.  
> Collapsed by default — click to expand.

### Mass Properties

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Mass** | `1.0` | Weight in kg |
| **Ix / Iy / Iz** | `1.0` each | Inertia tensor — controls how hard it is to rotate around each axis |

### Motion

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Kinematic** | Off | Turn on if the body is animated (not physics-driven) |
| **Disable Gravity** | Off | Turn on to make the body float |
| **Dominance Group** | `0` | Priority group for constraint solving (0–31) |
| **Linear Damping** | `0.0` | Air resistance on movement — higher = more drag |
| **Angular Damping** | `0.05` | Air resistance on rotation — higher = more drag |

### Velocity Limits

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Unbounded** (Linear) | On | No speed limit. Uncheck to set a max speed |
| **Max Linear Velocity** | `100.0` | Speed cap (only used when Unbounded is off) |
| **Max Angular Velocity** | `100.0` | Rotation speed cap |

### CCD (Continuous Collision Detection)

Prevents fast-moving objects from tunneling through thin geometry.

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Enable CCD** | Off | Turn on for fast-moving dynamic objects |
| **Enable CCD Friction** | Off | Apply friction during CCD passes |
| **Enable Speculative CCD** | Off | Alternative CCD mode |
| **Enable CCD Max Contact Impulse** | Off | Clamp contact forces during CCD |
| **Retain Accelerations** | Off | Keep accelerations across frames |
| **Min CCD Advance Coefficient** | `0.15` | Minimum CCD time step |

### Sleep

Controls when a dynamic body "goes to sleep" (stops being simulated to save performance).

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Sleep Threshold** | `0.005` | Energy below this = body sleeps |
| **Stabilization Threshold** | `0.0025` | Threshold for stabilization |
| **Wake Counter** | `0.0` | Seconds before sleep is allowed |

### Solver

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Min Position Iters** | `4` | More iterations = more accurate but slower |
| **Min Velocity Iters** | `1` | More iterations = more accurate but slower |

### Contact / Impulse

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Max Depenetration Velocity** | `7.0` | How fast objects push apart when overlapping |
| **Max Contact Impulse** | `100.0` | Maximum force from a single contact |
| **Contact Report Threshold** | `100.0` | When to report contact events |
| **Unbounded** checkboxes | On | Check to remove limits on the above values |

---

## Axis Locks Section

> Only visible when Actor Type is **RigidDynamic**.  
> Collapsed by default — click to expand.

Lock individual axes to prevent movement or rotation in that direction.

| Toggle | What It Locks |
|--------|--------------|
| **Lock Linear X/Y/Z** | Prevents the body from moving along that axis |
| **Lock Angular X/Y/Z** | Prevents the body from rotating around that axis |

Click the toggle buttons to enable/disable each axis lock.

---

## Export Section

Click **Export Collision XML / .bin** to open the export dialog.

See [Import & Export via File Menu](Import-Export-File-Menu) for full export dialog details.

---

## Typical Collision Workflow

### Creating New Collision from Scratch

1. Model or import your level/prop mesh
2. Select the mesh(es) you want collision for
3. In the **POM Collision** sidebar, click **Generate Collider**
4. Choose shape type and click OK
5. Adjust the actor name, shape dimensions, and physics properties in the sidebar panels
6. Click **Export Collision XML / .bin** to export

### Editing an Existing Collision

1. **File → Import → BG3 Collision XML** to load an existing `BLD_*.xml`
2. Select imported collision objects and adjust properties in the sidebar
3. **File → Export → BG3 Collision XML** to save changes
