# 🧠 Blender Knowledge Base

---

# 📦 Addons

## Bool Tool

### Operations
- **Difference** → Cut objects
- **Union** → Join objects
- **Intersect** → Keep overlapping parts
- **Slice** → Slice geometry

### Notes
- Use **Brush Boolean** for better control
- Parent cutters to object (so they move together)
- After applying:
  - Cutters connect via points
  - Bad topology → shading issues

### ⚠️ Important
- Beveling cutters can break shading if:
  - Connection is tangent
  - Geometry is stretched

---

# 🧱 Modelling

## Modifiers

### Generate Modifiers
Adds geometry:
- Array
- Bevel
- Subdivision

---

# 🎨 Shading / Normals

## Reflection via Normals

- Light depends on **face normals**
- Uneven normals → broken reflections

### Fixes
- Align normals properly
- Adjust bevel arcs
- Add more geometry (subdivisions)

### ⚠️ Thought
- Too many subdivisions → can look artificial

---

# 🔧 Blender Setup / Settings

- Enable Addons
- `N → View → Clip Start = 0.1`

## Render Settings
- Engine → Cycles
- Samples → 256

## Light Paths
- 6 / 3 / 3 / 4 / 0 / 4

## Film
- Transparent ON (HDRI lighting without background)

## Output
- Resolution → 2560 × 1440
- Format → TIFF
- Color Depth → 16-bit

---

# 🎯 Transform Concepts

## Pivot Point

- Bounding Box Center
- 3D Cursor
- Individual Origins
- Median Point
- Active Element

## Transform Orientation

- Global
- Local
- Normal
- Gimbal
- View
- Cursor
- Parent

---

# ⚙️ Workflow

## Destructive vs Non-Destructive

### Destructive
- Edit Mode operations:
  - Extrude
  - Inset
  - Scale

### Non-Destructive
- Modifiers
- Geometry not permanently changed

---

# 🎓 Learning Resources

- Beginner Blender Modelling
- Blender Bros
- Motion Design School
- Coloso Courses

---

# ⌨️ Keyboard Shortcuts

## View

- `N` → Right panel
- `T` → Left panel
- `Z` → View modes
- `~` → View directions
- `.` → Focus selected
- `5` → Ortho toggle
- `Tab` → Mode switch
- `Ctrl + Space` → Maximize panel
- `Ctrl + Alt + Space` → Fullscreen viewport

### Navigation
- `MMB + Drag` → Rotate
- `Ctrl + MMB` → Zoom

### Cursor / Snap
- `Shift + S` → Snap menu
- `Shift + Right Click` → Move cursor

---

## Selection

- `A` → Select all
- `Alt + A` → Deselect
- `B` → Box select
- `C` → Circle select
- `Ctrl + I` → Invert

---

## Transform

- `G` → Move
- `R` → Rotate
- `S` → Scale

### Axis Control
- `X / Y / Z`
- `Shift + Axis` → Exclude axis
- `Double tap axis` → Local axis

---

## General

- `Shift + A` → Add object
- `Shift + D` → Duplicate
- `X` → Delete
- `H` → Hide
- `Alt + H` → Unhide
- `Shift + H` → Isolate
- `/` → Local view
- `Shift + R` → Repeat

---

## Bool Tool

- `Ctrl + -` → Difference
- `Ctrl + +` → Union
- `Ctrl + /` → Slice
- `Ctrl + ]` → Intersect

---

## Edit Mode

- `Ctrl + R` → Loop cut
- `E` → Extrude
- `I` → Inset
- `Double I` → Individual inset
- `F` → Fill
- `Ctrl + B` → Bevel
- `K` → Knife

### Advanced
- `Alt + Click` → Loop select
- `Ctrl + Alt + Click` → Edge ring
- `Ctrl + + / -` → Grow/Shrink
- `L` → Linked select

### Mesh Operations
- `P` → Separate
- `M` → Merge
- `Ctrl + P` → Parent

---

# ❓ Questions / Doubts

1. Why apply scale after scaling?
2. Smooth vs Auto Smooth vs Face Normals?
3. If objects are joined and separated, does original shape distort?

---

# 🧠 Notes / Thoughts

## Reflection & Shading Insight

- Bad shading = bad normals or topology
- Bevel quality affects reflection heavily

### Fix Approaches
- Adjust vertex arcs
- Maintain smooth curvature
- Add geometry carefully

---

# ⚠️ Modifier Order

- Order matters a lot
- Applying randomly can break future edits

---
