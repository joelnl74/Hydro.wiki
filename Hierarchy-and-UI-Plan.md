# Hierarchy and runtime UI MVP plan

Drafted October 29, 2026; **revised the same day after review** (see [Changes after review](#changes-after-review)), then a final consistency pass. Status: **final plan; H1a, H1b, H2, H3 and most of H4 built Oct 29, 2026** (merged in #167); **UI1 built Oct 29, 2026, UI2 to UI5 Oct 30** (on `dev/ui-system`; all checked in the editor; see the notes under Part 2's steps). Part 2 is done; what is left is the open decision D5 and the UI's final art. **From Oct 30 the UI is tested in `Battle.hyscene`** (it already has a lot of UI worth making functional), not the Shrine Glade, which stays the visual showcase; D5 is the only open decision. Covers [#95](https://github.com/joelnl74/Hydro/issues/95) (Entity hierarchy, Roadmap S3) and [#164](https://github.com/joelnl74/Hydro/issues/164) (Runtime UI MVP, Roadmap U1–U7, cut down). The hierarchy comes first: the UI needs a canvas that owns its elements and a layout that resolves parent → child.

The UI is tested by rebuilding the two menus that are sprite rows today (the MVP inventory in `MvpScripts.h`, the battle command menu in `BattleScripts.h`) and by adding a dialogue box for `Npc Elder`.

## Goal

1. **Hierarchy:** a street lamp is one unit. Move the lamp post in the editor and its light, shadow and flame follow. Save it as a prefab and every instance brings its children.
2. **UI:** the inventory, the battle commands and the Elder's dialogue are real UI. They have text, nine-slice panels and keyboard focus, stay anchored when the Game window is resized, and stay crisp at integer scale. The `UI *` overlay sprites and the label sprite sheets they stand in for are deleted.

Anything that doesn't serve those two sentences is out of scope.

## Decisions

| # | Decision | Choice | Alternative | Status |
| --- | --- | --- | --- | --- |
| D1 | How the tree is stored | `RelationshipComponent { UUID Parent }` only. Children are derived, and the scene's existing entity order becomes the tree's depth-first order | Parent + FirstChild + NextSibling (as #95 suggested): three links that must agree, plus the entity order as a fourth source of truth | Agreed in review |
| D2 | World transforms | Recompute every entity every frame in one linear pass; no dirty flag | A dirty flag: scripts write `Translation` directly everywhere, so nothing would set it reliably. Add one only if profiling asks | Agreed in review |
| D3 | UI coordinates | **Y up**, Unity's `RectTransform` model (anchors 0,0 = bottom-left) | Y down (top-left origin) | Agreed in review |
| D4 | Text for the MVP | **Bitmap fonts** in BMFont `.fnt` format, drawn as quads through `Renderer2D` | FreeType + MSDF (the Roadmap's U1); moves to after the MVP | Agreed in review |
| D5 | Test bed canvas | 1920 x 1080 reference, `ScaleWithScreen`, smooth fonts (EB Garamond, Cinzel), closer to Octopath's menus but in the game's own art (decided Oct 30, 2026) | 480 x 270, integer scale: pixel UI that matches the sprites. The engine supports both through `ScaleMode` | **Decided** |
| D6 | Derived data | Everything computed from authored data lives in its own transient component, added when its source component is added, never during a pass: `WorldTransformComponent`, `UIResolvedRectComponent` | Runtime fields inside the authored component (component state rule 2) | Review |
| D7 | Blocking gameplay input | **Capture** is separate from **focus**: a visible canvas with `BlocksGameplayInput` captures; focus only says where navigation goes | `UI::HasFocus()` as the signal: breaks for a dialogue with no buttons | Review |

D4 doesn't lock in pixel text. A BMFont generated from any TTF at 32 px is a smooth font at 1x, so D5 stays open.

## Order of work

| # | Step | Branch |
| --- | --- | --- |
| 1 | **H1a** `RelationshipComponent`, pre-order invariant, hierarchy cache, load repair, validation | `dev/hierarchy` |
| 2 | **H1b** World transforms (`WorldTransformComponent`), world-space API, entity-reference remapping | `dev/hierarchy` |
| 3 | **H2** Migrate every world-space reader and writer | `dev/hierarchy` |
| 4 | **H3** Hierarchy window tree and prefab subtrees | `dev/hierarchy-editor` |
| 5 | **H4** Street lamps and Shrine lanterns in the test bed | `dev/hierarchy-editor` |
| 6 | **UI1** Canvas, authored and resolved rects, images, nine-slice | `dev/runtime-ui` |
| 7 | **UI2** BMFont, text layout and drawing | `dev/runtime-ui` |
| 8 | **UI3a** Keyboard focus, buttons, events, input capture | `dev/runtime-ui` |
| 9 | **UI3b** Pointer: hit testing, press / release, input modality | `dev/runtime-ui` |
| 10 | **UI4** Layout groups (on the resolved layout) | `dev/runtime-ui` |
| 11 | **UI5** Inventory, battle commands and Elder dialogue | `dev/runtime-ui` |

H1a, H1b and H2 are checkpoints (commits) on one branch: H1 alone changes nothing visible, and H2 is where regressions show. UI1 can start once H1b is in; it needs the tree and the derived-component rule, not the H2 migration.

---

## Part 1: Hierarchy (S3, #95)

### Data

```cpp
// Components.h. Saved, in CopyableComponents. An entity without it is a root.
struct RelationshipComponent
{
    UUID Parent = 0;   // 0 = root
};

// Components.h. Derived: written only by Scene::ResolveTransforms; not saved, not copied, not in the inspector.
// Added together with every TransformComponent (on_construct), removed with it (on_destroy).
struct WorldTransformComponent
{
    glm::mat4 Matrix{ 1.0f };
    glm::vec3 Translation{ 0.0f };   // decomposed once here, so readers don't each call glm::decompose
    glm::quat Rotation{ 1.0f, 0.0f, 0.0f, 0.0f };
    glm::vec3 Scale{ 1.0f };
};
```

`TransformComponent` keeps its fields and its meaning becomes **local** (relative to the parent). For a root, local and world are the same, so every existing scene, script and saved file keeps working unchanged.

**Adding the world component.** `Scene`'s constructor connects `m_Registry.on_construct<TransformComponent>()` (the vendored EnTT has it) to add a `WorldTransformComponent`, and `on_destroy` to remove it. So the component exists from the moment a transform does: created, loaded, duplicated, instantiated or copied for Play. The transform pass never changes the registry's structure; it only writes values. A debug assert in the pass checks that every entity with a transform has one.

### One order, kept as a depth-first list

`Scene::m_EntityOrder` already drives the hierarchy window, saving and `Scene::Copy`. It becomes the tree's **pre-order**, with this invariant:

> A parent comes before its children, and an entity's whole subtree is contiguous right after it.

Everything else follows from that:

- **World pass:** walk the list once. A parent's world matrix is always ready before its children need it.
- **Hierarchy window:** walk the list and indent by depth. No recursion and no second ordering.
- **Saving:** the file is written in list order.
- **Copy for Play:** recreates in list order with the same UUIDs, so `Parent` stays valid and nothing is remapped.

Scene keeps a private cache rebuilt whenever the order or a parent changes (`m_HierarchyDirty`): per list index, the parent's index and the depth. Children of an entity are the entries after it with depth + 1 until the depth drops back.

`ValidateHierarchy()` (debug builds only) checks the invariant, that every parent exists, and that there are no cycles. It runs after every structural edit: create with a parent, `SetParent`, `MoveEntity`, destroy, duplicate, prefab instantiation and load.

### Loading and repair

The serializer doesn't trust the file's order:

1. Create every entity of the file first (in file order), with its `Parent` UUID as read.
2. Check each `Parent`: a UUID that isn't in the scene, or the entity itself, makes the entity a root (warning with both names).
3. Detect cycles (walk up from each entity; an entity seen twice on its own walk): break the cycle by making the entity where it was found a root (warning).
4. Rebuild `m_EntityOrder` with a **stable depth-first walk**: roots in their file order, each entity's children in their file order.
5. `ValidateHierarchy()`.

A file written by Hydro is already in pre-order and comes out unchanged. A hand-edited or merged file gets repaired, never rejected.

### Scene API

```cpp
void   SetParent(Entity child, Entity parent, bool keepWorldTransform = true); // empty parent = make root
Entity GetParent(Entity entity);
void   GetChildren(Entity entity, std::vector<Entity>& out);   // direct children, in order
bool   IsAncestorOf(Entity ancestor, Entity entity);
uint32_t GetDepth(Entity entity);

glm::mat4 GetWorldTransform(Entity entity);                         // computed now by walking the parents: always current
bool      SetWorldTransform(Entity entity, const glm::mat4& world); // writes the local TRS that gives `world`; false = approximated

void ResolveTransforms();   // the world pass; public so the renderer and OnRuntimeStart can call it
```

- `SetParent` refuses cycles (parent inside the child's subtree) and moves the child's whole subtree to the end of the new parent's subtree. With `keepWorldTransform`, the local transform is rewritten so nothing jumps on screen. That's Unity's default, and what dragging in the hierarchy does.
- `MoveEntity` (reorder) moves the whole subtree and only among siblings. Dropping onto a row of a different parent reparents.
- `DestroyEntity` destroys the subtree, children first, deferred during a stage like today.
- `DuplicateEntity` duplicates the subtree with new UUIDs and remaps references inside it (next section).
- `GetWorldTransform` / `SetWorldTransform` are for code that needs the answer *now* (gizmo, inspector, physics write-back). Render and systems read the cached `WorldTransformComponent`.

**When the result can't be a TRS.** Under a rotated parent with non-uniform scale, a world matrix can contain shear that no local translation / rotation / scale reproduces. `SetWorldTransform` computes `inverse(parentWorld) * world`, decomposes it, and rebuilds a matrix from the decomposed TRS. If that differs from the requested local matrix beyond a small tolerance (or the decomposition fails), it keeps the decomposed TRS (the closest representable one), logs a warning once per entity, and returns false. Nothing relies on what `glm::decompose` does silently with shear.

### Entity-reference remapping

Duplicating a subtree and instantiating a prefab give entities new UUIDs, so every reference *inside* the copied set must follow. Today there are two kinds of reference: `RelationshipComponent::Parent` (H1) and the button's `Up / Down / Left / Right` (UI3a). Script properties can't hold entity references yet. More will come, so this lives in one place from the start:

```cpp
// Scene.cpp (static helper used by DuplicateEntity and PrefabSerializer::Instantiate).
// `remap` maps each copied entity's old UUID to its new one. A reference to an entity outside
// the copied set is kept as is (a duplicated child still points at the original's parent).
static void RemapEntityReferences(Scene& scene, const std::vector<Entity>& copies, const std::unordered_map<UUID, UUID>& remap);
```

It has one line per referencing field, so a new entity reference is one line. With the component registry (A6), each component registers its own remap function and this list goes away. `Scene::Copy` for Play keeps the UUIDs and doesn't remap.

### When world transforms are computed

| When | Why |
| --- | --- |
| `Scene::OnRuntimeStart`, **before** the 2D and 3D physics worlds are built (followed by `ResolveUILayout()`) | The Play copy's world components start at identity; bodies must be made from world transforms, not stale ones. Without this, every parented collider would start at the origin. The UI layout is resolved too, so the first frame's UI input (stage 0) hit-tests real rects instead of empty ones |
| Stage 4 "Transforms" (already reserved in `Scene::UpdateTransforms`, both updates) | Particles (stage 5) and next frame's physics see this frame's result |
| Start of `SceneRenderer::RenderEditor` / `RenderRuntime`: `scene.ResolveTransforms()`, then `scene.ResolveUILayout()` (two explicit calls) | Application systems run after the scene update (the diorama camera follows the player there). Without this, anything they move would lag a frame |

The pass costs one `mat4` multiply plus one decompose per entity, a few microseconds for the current scenes. That's why D2 drops the dirty flag.

Known lag: physics (stage 2) reads the world transform from the previous frame's pass, so a kinematic body under a moving parent trails by one frame. Roots, which is every body today, are unaffected.

### Who reads and writes what

| Code | Today | After |
| --- | --- | --- |
| `SceneRenderer`: sprites, meshes, sort depth, lights, sun, shadows, particles, selection and collider lines (~25 places) | `TransformComponent` (`.Translation`, `GetTransform()`) | `WorldTransformComponent` |
| `CameraComponent` view matrix | Transform | World |
| `UpdateParticles` emitter origin | Transform | World |
| `PhysicsWorld2D` / `PhysicsWorld3D` body creation, kinematic follow | Transform | World (`Translation` + `Rotation` from the world component; scale from the world matrix) |
| Physics write-back (dynamic 2D bodies, character bodies) | Writes `Translation` | `Scene::SetWorldTransform`. A root is a plain write, as before |
| Gizmo (`EditorLayer`) | Edits `GetTransform()` | Shows `GetWorldTransform`, writes through `SetWorldTransform`; Local / World mode still works |
| Inspector Transform section | Local | Local, labelled so |
| Scripts | Read and write `Translation` | Unchanged (local). Scripts that need world positions of children call `GetWorldTransform` |

Physics bodies should be roots or under unscaled parents. The inspector warns on a collider or character body whose parent chain has non-uniform scale.

### Prefabs

A prefab saves the root **and its subtree**. The `.hyprefab` gets `Entities:` (a list in pre-order) instead of `Entity:`. Files with the old single `Entity:` key still load. `Instantiate` loads the entities with new UUIDs, runs `RemapEntityReferences` over them, repairs the order like a scene load, and puts the instance's root at the end of the scene, or under a parent when dropped onto a hierarchy row.

### Editor (Hierarchy window)

- A real tree: arrows on rows that have children, indentation from depth, and open/closed state kept per entity for the session.
- Drag a row onto the **middle** of another row to make it a child, onto its **top or bottom edge** to place it before or after as a sibling, onto **Root** to unparent. This extends the current before/after drag.
- Context menu: **Create Child** (empty, sprite, light), **Unparent**, **Duplicate**, **Delete** (with children), **Save as Prefab** (with children).
- Selecting a child in the Editor view (click-to-select) selects the child.
- Rename `HierachyWindow` → `HierarchyWindow` in H3 (that file is being rewritten anyway; delete the old name and update includes, per the rename rule).

### Test bed

A **street lamp** in the Farm Village: the post sprite as the parent, with a `Light2DComponent` child, a `Shadow2D` child and the flame (an emissive sprite or particle emitter). Save it as `Prefabs/StreetLamp.hyprefab` and place a few instances along the road. The Shrine Glade's stone lanterns (mesh + light) get the same treatment, and one lantern gets a box collider on a child to check that parented bodies start in the right place. A row in `docs/TestBed.md` Features.

Edit the scenes in the editor; the builders are not in the repository right now (CLAUDE.md).

**Built (Oct 29, 2026)**: the three scenes are grouped into folders (see `docs/TestBed.md`, "Hierarchy" under each scene). The Farm Village's seven lamps are units (`Lamps/Lamp 1` to `7`: an empty parent at the post with the post, its box collider and its light as children), so the parented-collider check is on every lamp; the Shrine Glade's four stone lanterns are units the same way (`Lanterns/Lantern Plaza` ...), and so are the shrine hall, the torii and the farm's buildings. The battle arena's builder (`scripts/battle/build_arena.py`) writes its own folders and lantern units. Scripts now read and write world positions (`ScriptableEntity::GetWorldPosition` / `SetWorldPosition`, `DioramaView::Apply(cameraEntity, ...)` / `PlaceInWorld`), so interactables, characters and UI may sit under any parent; only sizes are still local (scripts assume unscaled parents). **Left**: `Prefabs/StreetLamp.hyprefab` (select `Lamps/Lamp 1`, **Save as Prefab**) and a `Shadow2D` child on the lamps.

### Steps

| Step | What | Done when |
| --- | --- | --- |
| **H1a** Tree | `RelationshipComponent`, the pre-order invariant and its cache, `SetParent` / `GetParent` / `GetChildren` / `MoveEntity` on subtrees, destroy subtrees, `EntitySerializer` (`Parent`, load repair), `ValidateHierarchy()` | A nested test scene saves and reloads unchanged; a hand-broken file (missing parent, cycle, child before parent) loads repaired with warnings; old scenes load unchanged |
| **H1b** World | `WorldTransformComponent` added on construct, `ResolveTransforms` (stage 4, `OnRuntimeStart` before physics, before rendering), `Get/SetWorldTransform` with shear handling, `RemapEntityReferences`, duplicate subtrees | World matrices are correct for a three-level chain with rotation and scale; duplicating a subtree keeps its internal parents and its outside parent |
| **H2** Readers | Every row of the table above: renderer, camera, particles, 2D and 3D physics, gizmo | The field scenes and the battle look and play exactly as before (all roots); a parented sprite, light and collider follow their parent, and the collider starts in the right place on Play |
| **H3** Editor + prefabs | Tree view, drag to reparent, context menu, prefab subtrees (old prefabs still load), the `HierarchyWindow` rename | Build a lamp by dragging in the hierarchy, save it as a prefab, drop it twice; Ctrl+D a lamp |
| **H4** Test bed | Street lamps in the Farm Village, lanterns in the Shrine Glade, TestBed row | The checks in the test bed paragraph above |

---

## Part 2: Runtime UI MVP (#164)

### Shape

- A **canvas** is an entity with `UICanvasComponent`, normally a root. Its UI **elements** are descendants with `UIRectComponent`. An element with no canvas above it isn't drawn (the inspector says so).
- **Nested canvases are not supported in the MVP.** A canvas below another canvas is ignored with a warning (inspector and once in the log).
- UI elements ignore `TransformComponent`. Their place comes from the rect, resolved in canvas pixels by `ResolveUILayout`. The inspector hides the Transform section on entities with a `UIRectComponent`.
- Draw order is the hierarchy order (pre-order: parents behind children, later siblings on top), canvas by canvas in `SortOrder`. One order, the one you see in the hierarchy window.
- UI is drawn in the overlay pass, **after the tonemap**, so DOF, bloom and grading never touch it. The art guide asks for exactly that ("Do not apply field-scene DOF, bloom or noisy pixel textures to menu text").
- **Each modal screen is its own canvas** (inventory, dialogue, battle commands), shown and hidden as a whole with the canvas's `Visible`. That's what makes input capture (D7) simple.

### Canvas and scaling

```cpp
enum class UIScaleMode : uint8_t
{
    IntegerScale = 0,  // largest whole multiple of ReferenceResolution that fits, at least 1; leftover space widens the canvas
    ScaleWithScreen,   // fractional scale to fit ReferenceResolution (smooth UI)
    ConstantPixelSize  // 1 canvas pixel = 1 view pixel
};

struct UICanvasComponent
{
    glm::vec2 ReferenceResolution{ 480.0f, 270.0f };
    UIScaleMode ScaleMode = UIScaleMode::IntegerScale;
    int32_t SortOrder = 0;            // higher on top
    bool Visible = true;              // false hides the canvas, and it captures nothing
    bool BlocksGameplayInput = false; // while visible, gameplay doesn't get keyboard input (D7)
    bool DrawDebug = false;           // outlines of the canvas and its rects in the Game window
};
```

With `IntegerScale` at 1920 x 1080 the scale is 4 and the canvas is exactly 480 x 270. At 1600 x 900 the scale is 3 and the canvas is 533 x 300: the extra space goes to the anchors, nothing stretches. **The scale is never below 1:** in a view smaller than the reference resolution (a small Game window), the canvas stays 1x and is cropped, rather than reaching zero. Positions are snapped to whole canvas pixels, so pixel art never shimmers.

### Rect and layout

Authored inputs and the computed result are separate components (D6), the same split as `TransformComponent` / `WorldTransformComponent`:

```cpp
// Authored: saved, copied, edited in the inspector. Never written by a system.
struct UIRectComponent
{
    glm::vec2 AnchorMin{ 0.5f, 0.5f };   // in the parent rect, 0..1
    glm::vec2 AnchorMax{ 0.5f, 0.5f };
    glm::vec2 Pivot{ 0.5f, 0.5f };
    glm::vec2 AnchoredPosition{ 0.0f };  // pivot's offset from the anchors, canvas pixels
    glm::vec2 SizeDelta{ 100.0f, 100.0f };
    bool Visible = true;                 // false hides the element and its subtree
};

// Derived: written only by Scene::ResolveUILayout; not saved, not copied, not in the inspector (shown read-only
// as "Resolved" in debug builds). Added together with every UIRectComponent (on_construct), removed with it.
struct UIResolvedRectComponent
{
    glm::vec2 Min{ 0.0f };               // canvas pixels, Y up
    glm::vec2 Max{ 0.0f };
    bool Visible = false;                // own Visible and every ancestor's, and the canvas's
    Entity Canvas;                       // the canvas it belongs to (empty: none, or nested and ignored)
};
```

This is Unity's `RectTransform` with the same maths, so the editor fields mean what a Unity user expects. `Visible` is UI-only. A general per-entity active flag would touch every system, so it stays out of this plan; worth its own issue.

`Scene::ResolveUILayout()` walks the pre-order list once. A canvas's rect is the scaled view; each element resolves against its parent's resolved rect. It runs as stage 6 in both updates and again before rendering (the explicit second call after `ResolveTransforms()`).

**Layout groups only change the resolved result.** `UILayoutGroupComponent { Direction (Vertical / Horizontal), Spacing, Padding, ChildAlignment, ControlChildWidth }` places its visible children one after another, writing their **`UIResolvedRectComponent`**. It never touches their `UIRectComponent`. Removing a layout group therefore leaves the children exactly as authored, and the editor never fights the layout. While a child is under a layout group, the inspector greys out its position fields and says "Driven by layout group". This is what makes a variable-length inventory list a matter of showing rows instead of computing offsets in a script.

### Visuals

```cpp
struct UIImageComponent
{
    AssetHandle Texture = 0;            // 0 = flat colour
    uint32_t SpriteIndex = 0;           // sprite sheet textures
    glm::vec4 Color{ 1.0f };
    glm::vec4 NineSlice{ 0.0f };        // borders in texture pixels: left, bottom, right, top; 0 = stretch (#81)
    bool FlipX = false;
    bool FlipY = false;
};

enum class UITextAlignH : uint8_t { Left = 0, Center, Right };
enum class UITextAlignV : uint8_t { Top = 0, Middle, Bottom };

struct UITextComponent
{
    std::string Text;                   // UTF-8; \n breaks a line
    AssetHandle Font = 0;
    glm::vec4 Color{ 1.0f };
    uint32_t Scale = 1;                 // whole multiples of the font's pixel size
    UITextAlignH AlignH = UITextAlignH::Left;
    UITextAlignV AlignV = UITextAlignV::Top;
    bool Wrap = true;                   // at the rect's width, on spaces
    float LineSpacing = 1.0f;           // times the font's line height
    int32_t VisibleCharacters = -1;     // -1 = all; the dialogue typewriter counts this up
};
```

- **Nine-slice clamping.** When the destination rect is smaller than the borders together (left + right wider than the rect, or bottom + top taller), the borders on that axis are scaled down proportionally to fit, and the centre has zero size. Corners never overlap or turn inside out.
- **Typewriter text.** Text is always laid out in full (line breaks and alignment from the whole string); `VisibleCharacters` only skips drawing the glyphs after that count. So text never re-wraps or shifts while it is revealed. It counts characters (code points) and skips spaces and line breaks.

Changes from the components added on October 29: `UICanvasComponent::Size` becomes reference resolution + scale mode + sort order + visibility + capture. `UIRectComponent` gets anchors and loses its debug flag to the canvas. `UIImageComponent` drops `TilingFactor` and gets nine-slice. `UITextComponent` drops Bold / Italic / Underline / Strikethrough (a bitmap font needs a separate face for each) and gets alignment, line spacing and `VisibleCharacters`. `UIButtonComponent` stops copying the image's fields (below).

### Fonts and text

- **`Font` asset** (`AssetType::Font`, `Renderer/Font.*`): read from an AngelCode **BMFont `.fnt`** (text format) with its page PNG(s) as `Texture2D` (nearest filtering), loaded through the `AssetManager` like a prefab (`Font::LoadUncached`). It keeps per-glyph texture rect, size, offset and advance, kerning pairs and line height.
- BMFont is what pixel-font packs, BMFont, Hiero and fontbm produce, so there's no importer to write beyond reading the `.fnt`. The test bed needs one font with a license that allows redistribution (CC0 or OFL) in `Assets/Fonts`. The engine itself still ships no font (A8).
- **`TextLayout`** (`Renderer/TextLayout.*`): a pure function from (text, font, scale, rect width, wrap, alignment, line spacing) to a list of glyph quads plus the text's size. It decodes UTF-8, breaks lines and applies kerning. Missing glyphs draw as `?` and are logged once per font.
- Drawing needs **no new shader**: each glyph is a `Renderer2D::DrawQuad(transform, texture, textureRect, tint)`, which already exists for sprite sheets.

### Interaction

```cpp
enum class UINavigation : uint8_t { Auto = 0, Explicit, None };
enum class UIInteractionState : uint8_t { Normal = 0, Focused, Pressed, Disabled };

struct UIButtonComponent
{
    bool Interactable = true;
    std::string Event;                          // name sent with Submit, e.g. "UseItem", "Attack"
    glm::vec4 NormalTint{ 1.0f };               // applied to the entity's UIImage / UIText
    glm::vec4 FocusedTint{ 1.0f, 0.95f, 0.75f, 1.0f };
    glm::vec4 PressedTint{ 0.8f, 0.8f, 0.8f, 1.0f };
    glm::vec4 DisabledTint{ 1.0f, 1.0f, 1.0f, 0.4f };
    UINavigation Navigation = UINavigation::Auto;
    UUID Up = 0, Down = 0, Left = 0, Right = 0;  // Explicit only; remapped by RemapEntityReferences
};
```

**`UIInteraction`** (`Scene/UI/UIInteraction.*`) holds the runtime state: the focused, hovered and pressed element, the active input modality, the last pointer position and the key-repeat timers. It follows component state rule 3, like `ParticleSimulation2D`: made in `OnRuntimeStart`, dropped in `OnRuntimeStop`. Nothing about focus is saved or copied.

#### Focus and capture are different things (D7)

| | Answers | Set by |
| --- | --- | --- |
| **Focus** | Which button gets navigation, Submit and Cancel | `UI::Focus(entity)`, keyboard navigation, pointer movement |
| **Capture** | Whether gameplay scripts get keyboard input this frame | Any canvas that is `Visible` with `BlocksGameplayInput` on |

- `UI::CapturesInput(scene)` is what the walk and interact scripts check, replacing the game's global `UIState::MenuOpen` (deleted in UI5; its name also clashed with UI types). A dialogue with no buttons captures; a HUD canvas with buttons doesn't.
- Cancel (Esc / Backspace / X) is sent while a capturing canvas is visible even when nothing is focused, to the topmost capturing canvas's scripts. That's how a button-less dialogue skips or closes.
- Showing a capturing canvas doesn't focus anything by itself; the script that opens it calls `UI::Focus(firstRow)`. Hiding a canvas drops focus from anything inside it.
- Capture blocks *other* gameplay scripts. The script that owns a capturing canvas (the director that opened the inventory, the dialogue script) keeps reading its own keys, such as Tab to close.
- **No same-frame carry-over.** The UI reads key *presses* (edges), not held keys, and a canvas that became visible this frame ignores UI input until the next frame. So the key press that opened a menu can't also submit its first row, and the Enter that closes the last dialogue line can't reach a menu opened by that line.
- UI keyboard handling (navigation, Submit, Cancel) only runs while a capturing canvas is visible or something is focused. While walking with only a HUD canvas, Enter, Space and Esc stay with the game.

#### Keyboard (UI3a)

- Arrows or WASD move focus. Auto navigation picks the nearest interactable button in that direction on the same canvas; Explicit uses the UUIDs. Enter / Space / Z submits; Esc / Backspace / X cancels. Holding a direction repeats after 0.35 s, every 0.1 s. These keys are constants in `UIInteraction` until action mapping (C1) exists; gamepad comes with C1.
- A key press sets the input modality to **Keyboard**.

#### Pointer (UI3b)

- The layer tells the scene where the pointer is in view pixels: `Scene::SetUIPointer(position, inside, down)`, called by `EditorLayer` from the Game window before `OnUpdateRuntime`, the same way `OnViewportResize` is. `UIInteraction` converts it to canvas pixels per canvas (scale and crop from the canvas rule above).
- Hit test in reverse draw order against the resolved rects of visible canvases; only interactable buttons are targets.
- **Input modality.** Pointer *movement* (more than 1 view pixel since the last frame) or a button press sets the modality to **Pointer**. Only then does hover move focus. A mouse resting over a button does nothing, so it never undoes keyboard navigation; the next real mouse move takes over again.
- **Press and release:**
  - Press over a button: it becomes *pressed* (state `Pressed`, tint) and focused.
  - Release over the **same** button: **Submit** event, exactly once.
  - Release anywhere else: the press is **aborted**: the button goes back to its normal or focused state, and **no event is sent**. In particular no Cancel event: Cancel is the Esc event that closes menus, and dragging off a button must not close the inventory.
  - Keyboard Submit while a pointer press is held is ignored, so one action can't submit twice.

#### Events to scripts

A new hook, `virtual bool ScriptableEntity::OnUIEvent(const UIEvent& event)`, where `UIEvent { Type (Submit, Cancel, FocusEnter, FocusExit), Entity Target, std::string Name }`. It's delivered to the scripts on the target first, then on each ancestor, until one returns true. So the menu script on the panel or canvas receives every row's Submit without each row needing a script. Delivery happens inside a stage, so `DestroyEntity` from the hook is deferred as usual.

**Stage order:** a new stage 0, `UpdateUIInput` (play only), runs **before the scripts**, so scripts see this frame's Submit and Cancel and `UI::CapturesInput` is already decided. Then scripts → physics → animation → transforms → particles → UI layout.

**Script facade** (`Scene/UI/UI.h`, plain functions like `Physics2D` / `Particles2D`): `UI::SetText`, `UI::SetVisible` (element or canvas), `UI::Focus(entity)`, `UI::ClearFocus`, `UI::GetFocused`, `UI::CapturesInput`, `UI::SetInteractable`. Scripts may also edit the components directly; the facade is for the things that touch `UIInteraction`.

### Rendering

`SceneRenderer::SubmitUI()`, in the overlay pass after `SubmitOverlaySprites`, in **`RenderRuntime` only** (the Game window). It does the following:

1. Collect visible canvases, sort by `SortOrder`.
2. Per canvas, an orthographic camera over view pixels (`Camera::Orthographic`, never `glm::ortho`) and the canvas scale; a scissor for the cropped case.
3. Walk its subtree in order: images (nine-slice as up to nine `DrawQuad`s with texture rects, clamped as above), then text glyphs. Skip entities whose resolved rect isn't visible. Snap to canvas pixels.
4. With the canvas's `DrawDebug`, outline each resolved rect with `Renderer2D::DrawRect`.

The Editor view doesn't draw screen-space UI: a canvas has no place in the 3D world. The Game window is the UI preview, in edit mode too. If the Game window doesn't draw outside Play today, UI1 makes it.

### Editor

- Inspector sections for every authored UI component. Rect gets typed fields plus **anchor presets** (a 4 x 4 grid of the usual Unity presets; Alt sets the pivot too). The derived components never appear (read-only in debug builds).
- **Create > UI > Canvas / Panel / Image / Text / Button / Vertical List** in the hierarchy. A Button is an image with a text child and a `UIButtonComponent`. Creating a UI element with no canvas selected makes a canvas first.
- Every new authored component in `EntitySerializer` (both ways, defaults), `CopyableComponents` and the wiki Components page. Derived components are in none of them.
- Dragging rects in a canvas view: after the MVP (U7).

### Test bed

| Screen | Where | Built from | Check by pressing Play |
| --- | --- | --- | --- |
| **Inventory** | `MVP Director` in the Shrine Glade and the Farm Village | `Inventory Canvas` (captures) → `Inventory Panel` (nine-slice, anchored right) → title text, `Item List` (vertical layout, one button row per item: name text + count text), footer text | Tab opens it; arrows move focus with key repeat; Enter uses the item (the potion count drops); Esc closes; the walk ignores input while it's open; a resting mouse doesn't steal focus, moving it does; clicking a row uses the item once; pressing a row and releasing off it does nothing; resizing the Game window keeps the panel at the right edge, crisp |
| **Battle commands** | `Battle.hyscene`, `BattleScript` | `Command Canvas` with six buttons (Attack, Skill A, Skill B, Guard, Potion, Run) and the message box as text | Same commands as now; `BattleScript::UpdateCommand` reacts to Submit events instead of reading keys; skills with no MP are buttons with `Interactable` off |
| **Dialogue** | `Npc Elder` | `Dialogue Canvas` (captures, no buttons) → `Dialogue Box` anchored bottom, stretched (AnchorMin 0,0 / AnchorMax 1,0): nine-slice frame, name plate, body text with wrap, blinking "next" arrow | E near the Elder opens it; text types in without re-wrapping; Enter finishes the line, then advances; Esc skips to the end; the last line closes it; the player can't walk while it's open |

The dialogue logic is a game script (`DialogueScript`, Oxygen) with the lines in code for now. A dialogue asset and script-property arrays come later. It receives Submit and Cancel through the capturing canvas, since there's no button to focus.

After the rebuild, delete the `UI Menu *`, `UI Message *`, `Command *` and `Message` sprites, the label rows of the sheets they used, and `UIState::MenuOpen`. Damage numbers, weakness icons and the "E: Talk" prompt are **world-space** and stay sprites until a world-space canvas exists (after the MVP).

### Steps

| Step | What | Done when |
| --- | --- | --- |
| **UI1** Canvas, rect, image | Reworked components; `UIResolvedRectComponent` added on construct; `ResolveUILayout`; scale at least 1 with cropping; serializer, inspector, Create > UI; `SubmitUI` for images with clamped nine-slice (#81); debug outlines; nested canvases ignored with a warning | A nine-slice panel anchored bottom-right stays put and crisp while the Game window is resized, at x1 (cropped), x2, x3 and x4; shrinking a nine-slice rect below its borders never inverts the corners; saving a scene writes no resolved data |
| **UI2** Font and text | `Font` asset (BMFont), `TextLayout`, `UITextComponent` drawing; a CC0/OFL pixel font in the project | Left, centre and right aligned, wrapped multi-line text with kerning; `VisibleCharacters` reveals it without re-wrapping; a missing glyph shows `?` |
| **UI3a** Keyboard and events | `UIInteraction`, `UIButtonComponent` and its states, keyboard navigation with repeat, Submit / Cancel, `OnUIEvent` with bubbling, `Visible` + `BlocksGameplayInput` on the canvas, `UI::CapturesInput`, the `UI::` facade, stage 0, remapping of the navigation UUIDs | A keyboard-only 3 x 3 button grid on a capturing canvas: navigation, Submit and Cancel reach a script on the canvas; the player doesn't walk while it's shown and walks again when it's hidden; a button-less capturing canvas still gets Cancel |
| **UI3b** Pointer | `SetUIPointer`, view-to-canvas conversion, hit testing, hover, press / release / abort, input modality | Mouse and keyboard alternate on the grid without fighting over focus; a click submits exactly once; release off the button sends nothing |
| **UI4** Layout group | `UILayoutGroupComponent` writing resolved rects only; inspector "Driven by layout group" | Hiding a row closes the gap; the list grows with its rows; removing the layout group leaves every child at its authored place |
| **UI5** Test bed | Inventory, battle commands, Elder dialogue; old sprite UI and `UIState::MenuOpen` deleted; TestBed rows | The three rows of the test bed table |

**UI1 as built (Oct 29, 2026):** as planned, with these differences. `UIResolvedRectComponent::Canvas` is a `UUID` (a component can't hold an `Entity`: `Components.h` only declares it). Drawing goes through a new `Renderer2D::BeginScreenOverlay(screenProjection)`: quads in view pixels are taken back through the scene's view-projection on the CPU, so no shader or uniform changed and no scissor is needed (the viewport crops). The canvas maths is `UILayout` (`Scene/UI/UILayout.*`: `GetCanvasMetrics`, `ResolveRect`, `BuildNineSlice`), shared by the layout pass, the renderer and the inspector. `UITextComponent` and `UIButtonComponent` already have their planned fields, are saved and have inspector sections. The test bed check is `UI Check Canvas` / `UI Check Panel` in the Shrine Glade (the old menu frame as a nine-slice). "Vertical List" in Create UI waits for UI4. UI1 also fixed `Camera::Orthographic(left, right, bottom, top, ...)`: its Y flip only negated the scale, which is wrong for an off-centre projection (the UI's view pixels); the whole Y row is flipped now (centred cameras are unchanged).

**UI2 as built (Oct 30, 2026):** as planned. `Font` (`Renderer/Font.*`, `AssetType::Font`, `.fnt`) keeps the parsed file as `FontData` (glyphs, kerning, line height; `Font::Parse`) and its pages as `Texture2D` assets, and warns when a page isn't filtered Nearest. `TextLayout::Layout(text, fontData, TextLayoutProperties, result)` returns glyph quads in whole pixels plus the size, line count and the count `VisibleCharacters` works on. The alignment enums moved to the renderer as `TextAlignH` / `TextAlignV` (the scene layer sits above it). The test bed font is Pixelify Sans (OFL) at its native 11 px, baked by a new `scripts/fonts/make_bmfont.py` (any TTF / OTF to a BMFont with its `.hymeta` files), and `UI Check Text` sits in the check panel. New text from Create UI uses the project's first font. Text isn't clipped to its rect.

**UI3a as built (Oct 30, 2026):** as planned, with two additions. The topmost capturing canvas is **modal**: while it is shown, a focus left on another canvas takes no keys. With nothing focused on a capturing canvas, **Submit** goes to the canvas too (the plan said Cancel; the dialogue in UI5 needs both). `UIInteraction::Update` runs on the previous frame's layout; the frame a canvas is shown it takes no keys (the plan's "no same-frame carry-over"). Button tints apply to the button's whole subtree (its label too) down to the next button. `MvpDirectorScript` (interaction and its Tab menu), `DioramaWalkScript` and `VillagerWalkScript` check `UI::CapturesInput` next to `UIState::MenuOpen` until UI5 deletes the latter. The check is a 3 x 3 grid and a button-less message (`UICheckScripts.h`, **U** in play mode), moved to the Battle scene with UI3b; `BattleScript` ignores its keys while a canvas captures input.

**UI3b as built (Oct 30, 2026):** as planned. `Scene::SetUIPointer(position, inside, down)` is set by `EditorLayer::UpdateGamePointer` from the Game window's image (and in full screen), view pixels with Y up. `UIInteraction::HitTest` goes through each canvas's scale and offset, topmost canvas first and last-drawn button first, interactable visible buttons only, the capturing canvas alone while it is shown. Movement over one view pixel or a press sets Pointer modality and only movement lets hover move the focus; a key press sets Keyboard. Press, release on the same button = one Submit; release elsewhere = aborted, no event; keyboard Submit is ignored while a press is held. The Pressed tint shows while the pointer stays over the pressed button

**UI4 as built (Oct 30, 2026):** as planned. One `UILayoutGroupComponent` with a `Direction` (vertical / horizontal), `Spacing`, `Padding`, `ChildAlignment`, `StretchCrossAxis` and `FitContent` (the list grows with its rows, around its pivot). `Scene::ResolveUILayout` calls `Scene::ArrangeUIChildren` when it reaches a group: the visible direct children with a rect are sized by their own rects, placed by the pure `UILayout::ArrangeGroup`, and their resolved rects are marked driven, so the walk uses them when it reaches the children. Authored rects are never written. The inspector greys out a driven child's anchors, position and pivot; **Create UI > Vertical List** makes a fitted list of three rows. Checked with the battle's command list (UI5).

**UI5 as built (Oct 30, 2026):** the three screens are runtime UI and `UIState::MenuOpen` is deleted.
- **Battle** (`Battle.hyscene`, the UI test scene from Oct 30): `Battle UI Canvas` is a HUD canvas (no capture) under the `Battle Director`, so its buttons' events bubble to `BattleScript::OnUIEvent`. `Command Panel` is a fitted vertical layout group with a header (hero and boost) and six command buttons (name and cost texts; unaffordable skills and an empty potion stock are not interactable). Added after review: a **target list** (`Target Panel`, in the commands' place) for Attack and damaging skills: a row per living enemy, focus moves the battle's target cursor (keys, Left / Right or the pointer), Submit strikes, Cancel goes back. The digit keys are gone; the boost moved to E / Q. The `Command *`, `Command Key *`, `Boost *` and `Message` sprites were deleted; the order chips, bars and numbers stay sprites.
- **Inventory** (Shrine Glade and Farm Village, under `MVP Director`): `Inventory Canvas` → `Inventory Panel` as planned, but the rows are the panel's own children (title, `Item 0` to `11`, footer in one fitted group: a nested fitted group doesn't size its parent yet). All twelve items fit, so no scrolling. Unusable items are greyed text but can be focused (Enter says "Not usable here").
- **Dialogue**: `Dialogue Canvas` with `DialogueScript` (`Scripts/DialogueScripts.h`) as planned; E opens it for any `Npc <Name>` (`GetNpcLines`), Esc closes it at once. The message box and the fade are runtime UI too (`Field HUD Canvas`, `Fade Canvas`); the "E: Talk" prompt over the player stays a sprite until world-space canvases.

**UI6 (added Oct 30, 2026), the game's look:** D5 decided for the 1920 x 1080 canvas. Engine: World canvases (`UICanvasComponent::Space`, `WorldSize`, `WorldPivot`; placed through the primary camera by `Scene::PlaceUICanvas`, `Scene::GetUICanvasMetrics` for the renderer and the pointer), `UIScrollViewComponent` (scroll, clip, focus following, scrollbar thumb; `Scene::ScrollUIView`, `UIResolvedRectComponent::ClipMin / ClipMax`), `UIFocusVisibilityComponent`, text shadows, smooth fonts (`FontData::Smooth`, Linear pages). Art: `Assets/UI` drawn by `scripts/ui/make_ui_art.py` (ink ribbons with bronze fittings, a vermilion cursor, washi paper, shield badge, diamond chips), structured after the Octopath references but original. `scripts/ui/build_game_ui.py` builds the battle's UI (turn order with sprite portraits, party status, banner, command and target lists with a help line, World-canvas enemy info under each enemy) and the field's (World-canvas prompt, message banner, a scrolling inventory with details, party and help bar, washi dialogue); `scripts/ui/preview_ui.py` draws them offline.

---

## Risks and open points

- **The pre-order invariant has to hold everywhere.** Every structural edit must keep subtrees contiguous; `ValidateHierarchy()` after each one, in debug builds, catches mistakes where they happen.
- **Shear.** Handled by `SetWorldTransform` (closest TRS, warning), but a parented body under non-uniform scale still collides as its decomposed shape. MVP rule: bodies are roots or under unscaled parents; the inspector warns.
- **Undo (#165).** Reparent and reorder are structural edits. The planned snapshot-before/after undo needs to capture `Parent` and the entity's place in the order, and whole subtrees for create and delete. Derived components never need snapshotting, since they're recomputed. Design the undo snapshot with this in mind, since #165 comes right after.
- **Fonts and localization.** Bitmap fonts cover Latin text. CJK (G8) means large atlases or FreeType at runtime; that is when MSDF/FreeType (the original U1) comes back.
- **Open:** whether the inventory needs scrolling now (more items than rows). The art guide says focus must never scroll off-screen; a scroll view is U6. If the list fits in the MVP, it waits.
- **Open:** D5, and the field UI's final look: nine-slice panel and cursor in the wood / bronze / cloth language of `10_UI_AND_WORLD_MAP_ART_GUIDE`. Placeholder frames are fine for UI1–UI4.

## Not in the MVP

World-space canvases (prompts, damage numbers), nested canvases, toggles, sliders, scroll views, input fields, dropdowns (U6), dragging rects in the editor (U7), MSDF/FreeType, rich text, localization, gamepad (with C1), UI animation and tweens, a general entity active flag, prefab overrides (G4), importing glTF node trees as hierarchies.

## Files touched

| Step | Files |
| --- | --- |
| H1a | `Scene/Components/Components.h`, `Scene/Scene.*`, `Scene/EntitySerializer.cpp`, `Scene/SceneSerializer.cpp`, `docs/SceneAndECS.md` (hierarchy section, remove "no hierarchy" gap) |
| H1b | `Components.h`, `Scene/Scene.*` (signals, `ResolveTransforms`, world API, `RemapEntityReferences`, `OnRuntimeStart` order), `docs/SceneAndECS.md` (stage 4, derived components) |
| H2 | `Renderer/SceneRenderer.*`, `Scene/ParticleSimulation2D.cpp`, `Physics/PhysicsWorld2D.cpp`, `Physics/PhysicsWorld3D.cpp`, `Oxygen/src/EditorLayer.cpp` (gizmo), `InspectorWindow.cpp` (scaled-parent warning) |
| H3 | `Oxygen/src/EditorWindows/HierarchyWindow.*` (renamed from `HierachyWindow.*`), `InspectorWindow.cpp`, `Scene/Prefab.*`, `Scene/PrefabSerializer.cpp` |
| H4 | `FarmVillage.hyscene`, `ShrineGlade.hyscene`, `Prefabs/StreetLamp.hyprefab`, `docs/TestBed.md` |
| UI1 | `Components.h`, `Scene/Scene.*` (`ResolveUILayout`), `Scene/UI/UILayout.*` (new), `Renderer/SceneRenderer.*`, `EntitySerializer.cpp`, `InspectorWindow.cpp`, `HierarchyWindow.cpp` |
| UI2 | `Asset/Asset.h` (`AssetType::Font`), `Asset/AssetManager.cpp` (loader), `Renderer/Font.*`, `Renderer/TextLayout.*` (new), `SceneRenderer.cpp` |
| UI3a | `Scene/UI/UIInteraction.*`, `Scene/UI/UI.h` (new), `Scene/Scripting/ScriptableEntity.h`, `Scene/Scene.*` (stage 0), `Components.h`, inspector, serializer |
| UI3b | `Scene/UI/UIInteraction.*`, `Scene/Scene.*` (`SetUIPointer`), `EditorLayer.cpp` |
| UI4 | `Components.h`, `Scene/UI/UILayout.cpp`, inspector, serializer |
| UI5 | `Oxygen/src/Scripts/MvpScripts.h`, `BattleScripts.h`, a new `DialogueScript`, the three scenes, `Assets/Fonts`, `docs/TestBed.md` |

Every step follows the `docs/` rules (`namespace Hydro` only, no `!`, braces everywhere, components as plain data, systems as functions over views). Every step also updates `docs/CodeMap.md`, adds rows to "Names we checked" in `docs/Subsystems.md` (`RelationshipComponent`, `WorldTransformComponent`, `UIResolvedRectComponent`, `UIInteraction`, `UI`, `Font`, `TextLayout`, `UIInteractionState`), updates the wiki Components page and regenerates the wiki with `scripts/regen_wiki.py`. Each ends with `scripts/check.sh` and an MSVC Debug build.

## Changes after review

Review of October 29, 2026 (hierarchy 9/10, UI 8/10). What changed in this page:

| Review point | Change |
| --- | --- |
| Don't add `WorldTransformComponent` during the pass | Added with every `TransformComponent` through `on_construct`, removed with `on_destroy`; the pass only writes values (D6) |
| Resolved rect out of `UIRectComponent` | New derived `UIResolvedRectComponent`; `UIRectComponent` holds only authored inputs |
| Layout groups mustn't overwrite authored fields | They write resolved rects only; the inspector shows driven fields as such |
| Centralize entity-reference remapping | `RemapEntityReferences` in one place, used by duplicate and prefab instantiation; moves into the component registry (A6) later |
| Input capture separate from focus | `UICanvasComponent::Visible` + `BlocksGameplayInput`, `UI::CapturesInput`; each modal screen is its own canvas (D7) |
| Resting pointer mustn't steal focus | Input modality; hover moves focus only after real pointer movement |
| Define `SetWorldTransform` for shear | Closest decomposed TRS, warning once, returns false |
| Resolve transforms before physics at runtime start | `OnRuntimeStart` calls `ResolveTransforms` before building the physics worlds |
| Load repair | Create all, check parents, break cycles, stable depth-first rebuild, `ValidateHierarchy` |
| UI edge cases | Integer scale at least 1 with cropping; nine-slice clamping; nested canvases unsupported; typewriter after full layout; press / release rules |
| Naming of derived-state resolution | Two explicit calls, `ResolveTransforms()` then `ResolveUILayout()` |
| Split UI3 | UI3a keyboard and events, UI3b pointer; H1 split into H1a / H1b |

One review suggestion was changed: "release elsewhere → cancel" became **abort the press, no event**, because Cancel is the Esc event that closes menus.

**Final consistency pass** (same day, after the review was re-read; it raised nothing new):

| Gap found | Change |
| --- | --- |
| `UIResolvedRectComponent::Canvas` was an `entt::entity`, against the components rule (refer to entities by `Entity` or `UUID`) | Now an `Entity` |
| First Play frame: stage 0 would hit-test rects that hadn't been resolved yet | `OnRuntimeStart` also calls `ResolveUILayout()` |
| The key that opens a menu could also submit its first row | Edge-triggered keys; a canvas shown this frame ignores input until the next |
| Capture would also block the script that owns the menu | Capture blocks other gameplay scripts; the owner keeps its own keys |
| Enter / Esc could be eaten by a HUD canvas while walking | UI keyboard handling only while a canvas captures or something is focused |

## GitHub issues to open (one per step)

1. H1a + H1b + H2: tree, world transforms, migrate readers (#95)
2. H3: Hierarchy window tree, reparent by drag, prefab subtrees
3. H4: Street lamp and lantern prefabs in the field scenes
4. UI1: Canvas scaling, authored and resolved rects, nine-slice images (#164, #81)
5. UI2: BMFont font asset and text
6. UI3a: Keyboard focus, buttons, `OnUIEvent` and input capture
7. UI3b: Pointer interaction and input modality
8. UI4: Layout groups on the resolved layout
9. UI5: Inventory, battle commands and Elder dialogue on the new UI
