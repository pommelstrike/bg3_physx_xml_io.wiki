# 🔗 POM Chain Tab

The **POM Chain** tab in the 3D viewport sidebar is where you create, configure, and export spring chain physics for BG3 hair and cloth.

> Press **N** in the 3D viewport to open the sidebar, then click the **POM Chain** tab.

---

## Spring Armature Section

At the top of the panel, you'll see the **Spring Armature** picker.

### What It Does

- Set the armature that your spring chain should follow in the viewport
- When you import a spring XML, kinematic (anchor) segments get **Child Of** constraints so they stick to the correct bones
- This is **viewport-only** — it does NOT affect the exported XML or `.bin` file

### How to Set It

1. Click the armature picker field
2. Select your character's armature from the scene
3. If you don't set one, importing will still work but segments won't follow the rig

> ⚠️ If no armature is selected, the panel shows a red warning: "Required before importing a spring XML"

---

## Create Section

This section has buttons for creating new spring chains.

### Import XML as Editable Chain

- Opens a file browser to select a `HAIR_*_Spring*.xml` file
- Creates a full hierarchy of editable empty objects representing the chain
- Restores all physics properties (mass, damping, joints, swing limits, etc.)
- If an armature is set, kinematic segments get viewport constraints

### New Chain Root (blank)

- Creates a new empty chain root (a plain axes empty named `BG3_SpringChain`)
- Use this when building a chain from scratch
- You then add segments to it one by one

### Add Anchor / Add Segment

| Button | What It Creates | Mass | Joint | Display |
|--------|----------------|------|-------|---------|
| **Add Anchor** | A kinematic (animated) first segment | 10.0 | No joint | Sphere |
| **Add Segment** | A dynamic (physics-driven) segment | 1.0 | Auto-creates D6Joint | Plain axes |

**How to use:**
1. Select the chain root (or an existing segment) in the viewport
2. Click **Add Anchor** for the first segment, or **Add Segment** for additional ones
3. The new segment appears slightly below its parent
4. Repeat to build the chain

### Chain from Selected Bones

Automatically builds a spring chain from an armature's selected bones.

**How to use:**
1. Select an armature
2. Switch to **Pose Mode**
3. Select the bones you want in the chain
4. Click **Chain from Selected Bones**

**What happens:**
- A chain root is created at the armature's location
- Each selected bone becomes a segment
- The first bone becomes a kinematic anchor (mass=10)
- Remaining bones become dynamic segments with decreasing mass
- D6Joints are auto-created between each segment and its parent
- Swing angles increase with depth (stiffer at root, more flexible at tips)

---

## Chain Properties (when a BG3_CHAIN root is selected)

When you select the chain root empty, you see:

### Aggregate Settings

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Wrap in Aggregate** | On | Groups all actors in an `<Aggregate>` XML element |
| **Self Collision** | Off | Allow segments in the chain to collide with each other |
| **Max Actors** | `128` | Maximum number of actors in the aggregate |

### Material

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Static Friction** | `1.0` | Surface stickiness at rest |
| **Dynamic Friction** | `1.0` | Surface sliding resistance |
| **Restitution** | `0.0` | Bounciness (0 = none, 1 = full) |

### Armature Constraints (Viewport Only)

Click **Update from Current Scene Armature** to re-apply viewport constraints to all kinematic segments. Use this if you:
- Changed the armature
- Imported without an armature set
- Renamed bones

---

## Segment Properties (when a BG3_RD segment is selected)

When you select a segment empty, you see its full physics configuration.

### Basic Properties

| Setting | What It Does |
|---------|-------------|
| **Actor Name** | Name written to the XML. Usually matches the bone name |
| **Kinematic** | Turn on for the anchor segment (driven by animation, not physics) |
| **Mass** | Weight of this segment. Anchors are typically 10, regular segments 1–4 |
| **Linear Damping** | Movement drag (default 0.05) |
| **Angular Damping** | Rotation drag (default 0.07) |
| **Max Linear Vel** | Speed cap (default 3.0) |
| **Max Angular Vel** | Rotation speed cap (default 4.0) |
| **Disable Gravity** | Make this segment float |

### Capsule Shape

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Capsule Shape** | Off | Enable to give this segment a capsule collision shape |
| **Capsule Radius** | `0.02` | Radius of the capsule |
| **Capsule Half Height** | `0.05` | Half the cylinder portion height |

### D6Joint to Parent

This section appears when the segment has a joint connecting it to its parent.

#### Basic Joint Settings

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Has D6Joint to Parent** | On/Off | Enable/disable the joint |
| **Joint Name** | Auto-generated | Name for the joint in the XML |
| **Project to Actor0** | On | Helps prevent joint drift |

#### Motion Axes

Each axis can be set to **Locked**, **Limited**, or **Free**:

| Axis | Default | What It Controls |
|------|---------|-----------------|
| **X** | Locked | Linear movement along X |
| **Y** | Locked | Linear movement along Y |
| **Z** | Locked | Linear movement along Z |
| **Twist** | Locked | Rotation around the main axis (roll) |
| **Swing1 (Sw1)** | Limited | Swing rotation (pitch) |
| **Swing2 (Sw2)** | Limited | Swing rotation (yaw) |

> Typical BG3 setup: all linear axes locked, twist locked, both swings limited.

#### Pyramid Swing Limit

Controls how far the segment can swing away from its parent.

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Y Min / Y Max** | ±0.0698 rad (±4°) | Min/max swing angle around Y |
| **Z Min / Z Max** | ±0.0698 rad (±4°) | Min/max swing angle around Z |
| **Stiffness** | `5000.0` | Spring force pulling back to center — higher = stiffer |
| **Damping** | `500.0` | Velocity damping — higher = less oscillation/bounce |

#### Drive Springs

Spring forces that drive the joint back toward its rest orientation.

| Setting | Default | What It Does |
|---------|---------|-------------|
| **Swing Stiffness** | `5000.0` | Stiffness of the swing drive spring |
| **Swing Damping** | `500.0` | Damping of the swing drive |
| **Twist Stiffness** | `5000.0` | Stiffness of the twist drive spring |
| **Twist Damping** | `500.0` | Damping of the twist drive |

**Tuning tips:**
- **Stiffer chain** → increase stiffness values
- **More flowing/loose** → decrease stiffness values
- **Less bounce/oscillation** → increase damping
- **Snappier response** → increase both stiffness and damping together

---

## Export Section

At the bottom of the panel:

1. **Select the chain root** (the `BG3_CHAIN` empty)
2. Click **Export Spring XML / .bin**
3. See [Import & Export via File Menu](Import-Export-File-Menu) for the export dialog details

---

## Typical Spring Chain Workflows

### Workflow A: Edit an Existing Spring

1. Set the **Spring Armature** in the sidebar
2. Click **Import XML as Editable Chain** and select your `HAIR_*_Spring.xml`
3. Select individual segments and tweak properties in the sidebar
4. Select the chain root and click **Export Spring XML / .bin**

### Workflow B: Build from an Armature

1. Select your armature, switch to **Pose Mode**
2. Select the bones you want in the chain
3. Click **Chain from Selected Bones**
4. Adjust segment properties (mass, swing angles, stiffness, damping)
5. Select the chain root and export

### Workflow C: Build Manually

1. Click **New Chain Root (blank)**
2. With the chain root selected, click **Add Anchor** for the first segment
3. Select the anchor, click **Add Segment** for the next one
4. Repeat until the chain is complete
5. Configure each segment's properties
6. Select the chain root and export
