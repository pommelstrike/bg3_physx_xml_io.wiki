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
| **Shape** | Convex / CoACD Decompose / Box / Capsule / Sphere | The type of collision shape to create |
| **Actor Type** | RigidStatic / RigidDynamic | Static = immovable, Dynamic = simulated physics |
| **Match Mesh Size** | Checkbox | Automatically fit the collider dimensions to your selection's bounding box |
| **Vertices to Sample** | 4–400 (Convex only) | How many vertices to use when building a convex hull |

### Shape Types Explained

| Shape | Best For | How It's Built |
|-------|----------|---------------|
| **Convex** | Simple to moderately complex objects | Samples vertices from your mesh in **Edit Mode**, then wraps them in a convex hull. Requires Edit Mode with vertices selected |
| **CoACD Decompose** | Concave or complex objects that need multiple convex parts | Automatically decomposes the mesh into multiple convex parts using the CoACD library. Runs in a background thread so Blender stays responsive. Each part gets a unique viewport color |
| **Box** | Simple rectangular shapes | Creates a box sized to your selection's bounding box |
| **Capsule** | Cylindrical/rounded shapes like limbs | Creates a capsule (sphere + cylinder) fitted to the bounding box |
| **Sphere** | Round objects | Creates a sphere fitted to the bounding box |

### CoACD Decompose — Detailed Settings

When you select **CoACD Decompose** as the shape type, additional parameters appear:

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Threshold** | `0.090` | Concavity threshold — lower values produce more parts with finer detail. Typical BG3 range: 0.02–0.08 |
| **MCTS Iterations** | `60` | Monte Carlo Tree Search iterations — more iterations = better cutting planes, but slower |
| **Preprocess** | Auto | Manifold preprocessing mode: Auto (detect), On (always preprocess via SDF), Off (skip — input must be manifold) |
| **Max Hull Vertices** | `64` | Decimate each convex hull to this many vertices (PhysX 4.1 limit is 255) |

> ⚠️ If CoACD is not installed, a red error message appears in the dialog directing you to **Edit → Preferences → Add-ons → pommelstrike BG3 Physics → Install CoACD**.

**What happens when you run CoACD:**
1. The selected meshes are combined and triangulated
2. CoACD processes the mesh in a **background thread** (Blender UI stays responsive)
3. A progress indicator appears in the cursor
4. When done, each convex part becomes a separate Blender mesh object in the POM Collision collection
5. Each part gets a **unique viewport color** (golden-ratio hue stepping) and the viewport switches to Object color shading
6. Parts that exceed 255 vertices trigger a warning

### Set Collider Display

Click **Set Collider Display** to apply the cyan wireframe display style to any selected mesh objects. Useful if you imported or created objects manually and want them to look like authored colliders.

### Tris → Quads (Copy)

Click **Tris → Quads (Copy)** to duplicate the selected mesh(es) and convert triangles to quads on the copies. Originals are untouched.

- Copies are placed in a **"POM Quad Copies"** collection
- Object and mesh data names are suffixed with `_quad`
- Only available in **Object Mode** with mesh objects selected

**Settings:**

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Max Face Angle** | 40° | Maximum face angle for pairing triangles into quads |
| **Max Shape Angle** | 40° | Maximum shape angle for pairing |
| **Compare Materials** | On | Only pair tris with matching materials |
| **Compare Seams** | Off | Only pair tris across non-seam edges |
| **Compare Sharp** | Off | Only pair tris across non-sharp edges |
| **Compare UVs** | Off | Only pair tris with matching UVs |
| **Compare VCols** | Off | Only pair tris with matching vertex colors |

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
| **ConvexMesh** | ☑ Force Convex Hull — re-computes the hull on export. ☑ CoACD Decompose at Export — run CoACD on each island at export time. Also shows a **Count Islands / Shapes** button to preview how many separate shapes will be exported |
| **Box** | Half X, Half Y, Half Z — the half-extents of the box. Click **Auto from Bounding Box** to fill these from the object's current dimensions |
| **Capsule** | Radius, Half Height. Click **Auto from Bounding Box** to auto-fill |
| **Sphere** | Radius. Click **Auto from Bounding Box** to auto-fill |
| **TriangleMesh** | No extra settings — exports the triangulated mesh as-is |

### CoACD Decompose at Export (ConvexMesh only)

When **CoACD Decompose at Export** is enabled on a ConvexMesh object, the exporter runs CoACD on each mesh island at export time, producing multiple `<ConvexMesh>` shapes per island instead of a single convex hull. This is intended for concave-but-connected meshes.

| Setting | Default | What It Does |
|---------|---------|-------------|
| **CoACD Decompose at Export** | Off | Enable per-island CoACD decomposition during export |
| **CoACD Threshold** | `0.090` | Concavity threshold (lower = more parts) |
| **CoACD MCTS Iterations** | `60` | Search iterations (more = better cuts, slower) |
| **CoACD Preprocess** | Auto | Manifold preprocessing mode |
| **CoACD Max Hull Vertices** | `64` | Decimate each convex hull to this many vertices |

> ⚠️ If CoACD is not installed and this option is on, the exporter falls back to standard per-island convex hulls with a warning.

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
| **Min CCD Advance Coefficient** | `0.15` | Minimum CCD time step |

### Sleep

Controls when a dynamic body "goes to sleep" (stops being simulated to save performance).

| Setting                     | Default  | What It Does                    |
| -----------------------------| ----------| ---------------------------------|
| **Sleep Threshold**         | `0.005`  | Energy below this = body sleeps |
| **Stabilization Threshold** | `0.0025` | Threshold for stabilization     |
| **Wake Counter**            | `0.0`    | Seconds before sleep is allowed |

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
| **Retain Accelerations** | Off | Keep accelerations across frames |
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

After exporting, the **Open Output Folder** button becomes available — click it to open the last export directory in your system file browser.

See [Import & Export via File Menu](Import-Export-File-Menu) for full export dialog details.

---

## Visual Guide: Authored vs Imported Colliders

The addon uses different display styles so you can tell authored and imported colliders apart:

| Type | Display Style | Color | When |
|------|--------------|-------|------|
| **Authored** (Generate Collider) | Wireframe | Cyan | Created via Generate Collider or Set Collider Display |
| **Imported** (File → Import) | Solid | Muted purple | Imported from BG3 XML files |

---

## Typical Collision Workflow

### Creating New Collision from Scratch

1. Model or import your level/prop mesh
2. Select the mesh(es) you want collision for
3. In the **POM Collision** sidebar, click **Generate Collider**
4. Choose shape type and click OK
5. Adjust the actor name, shape dimensions, and physics properties in the sidebar panels
6. Click **Export Collision XML / .bin** to export

### Using CoACD for Complex Shapes

1. Select your concave mesh (Object Mode)
2. Click **Generate Collider** → choose **CoACD Decompose**
3. Adjust threshold and iterations if needed
4. Click OK — CoACD runs in the background
5. When done, multiple convex parts appear in the viewport with unique colors
6. Select the chain root and export

### Editing an Existing Collision

1. **File → Import → BG3 Collision XML** to load an existing `BLD_*.xml`
2. Imported shapes appear as **purple solid** meshes (distinguishing them from authored cyan wireframes)
3. Select imported collision objects and adjust properties in the sidebar
4. **File → Export → BG3 Collision XML** to save changes
