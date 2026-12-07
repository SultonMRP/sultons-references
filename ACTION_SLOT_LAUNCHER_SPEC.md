# Action-slot launchers — conversion spec for Custom Flyouts

**Audience:** addon author.  
**Client:** World of Warcraft Forever / Camelot, `## Interface: 16001`.  
**Subject:** turn the flyout *launcher* (the main icon the player clicks on the HUD) into a real action-bar button, not a floating widget that is merely snapped over an empty slot.  
**Status:** design document. No code in this file is production-ready; it is the contract.

This document never names other addons. It describes client APIs, Custom Flyouts' current architecture, and the architecture required to occupy a Blizzard action slot the way a spell, item or macro does.

---

## 1. What the requester wants

Players treat action bars as inventory for abilities. They expect:

1. Drag a flyout from a catalog onto a bar slot, the same way they drag a spell.
2. The slot is *occupied*. Empty-slot hiding, paging, stance bars, Edit Mode, and bar lock all treat it as full.
3. The slot's existing keybind fires the flyout (cast the remembered action, or open the menu — configurable).
4. Pickup the flyout off the bar with the same modifier + drag used for any other action.
5. Dropping a spell/item/macro *onto* that slot replaces the flyout (the flyout returns to the cursor, or is removed).
6. The same flyout definition can sit on more than one slot at once.

That is a different product from Custom Flyouts 1.9 docking.

---

## 2. Why 1.9 docking is not this

`Docking.lua` + `Buttons.lua:Layout` already parent the launcher to a named stock button (`ActionButtonN`, `MultiBarBottomLeftButtonN`, …), match size, and install a visibility driver for main-bar page / vehicle / possess.

That is **visual attachment**. The README is explicit and correct:

> This is a custom secure button visually attached to a Blizzard button, not an action placed into the underlying slot. Mouse clicks use the flyout; the standard slot's keybinding is unchanged. No stock actions, macros, keybindings or protected action attributes are rewritten.

Consequences the requester is hitting:

| Behaviour | Current docking | Occupied-slot launcher |
| --- | --- | --- |
| `HasAction` / `C_ActionBar.HasAction` | false (slot still empty) | true |
| Empty buttons hidden | flyout vanishes with the empty chrome, or the player must force empty buttons visible | slot stays shown because it is full |
| Slot keybind | still bound to the *empty* stock button; does nothing useful | stolen onto the overlay via `SetOverrideBindingClick` |
| Pickup | Shift-drag MOVE handle; custom preview | native action-bar drag (respect `lockActionBars`) |
| Drop a spell on the slot | ignored / fights the overlay | replaces occupancy; flyout leaves the slot |
| Main-bar page 2 vs page 1 | one overlay per *frame*; page 2 of `ActionButton1` cannot hold a different flyout than page 1 | one overlay per *action slot index* (1–180+); two overlays may share `ActionButton1` and take turns via a state driver |
| Copies | one launcher frame per flyout index (max 10) | N overlays, keyed by slot, pointing at catalog IDs |
| Stance / bonusbar | hide on bonusbar (current `DockVisibility`) | occupancy lives in the bonusbar's *own* slot range, like a real action |

Do not extend docking until it “feels” like a bar button. Occupancy is a different data model.

---

## 3. Hard client invariant

**There is no action type `flyout` that addons can `PlaceAction`.**  
`GetActionInfo(slot)` returns Blizzard types only (`spell`, `item`, `macro`, `companion`, `equipmentset`, `summonpet`, `summonmount`, …). Custom Flyouts cannot write a new type into the action array.

Therefore every “flyout on a bar” is two objects sitting on the same slot:

```
┌─────────────────────────────────────────┐
│ Stock action button (ActionButton3, …)  │
│   action[slot] = dummy macro            │  ← occupancy (HasAction == true)
│   ┌───────────────────────────────────┐ │
│   │ Overlay CheckButton               │ │  ← interaction (clicks, icon, arrow)
│   │ inherits ActionButtonTemplate +   │ │
│   │ SecureActionButtonTemplate        │ │
│   │ SetAllPoints(stock button)        │ │
│   │ global name for keybinds          │ │
│   └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

- The **dummy macro** is never meant to be clicked. It exists so the UI does not treat the slot as empty.
- The **overlay** is the real launcher. It is *your* frame. You may `SetAttribute`, `SetOverrideBindingClick`, wrap OnClick, and parent your menu to it.
- **Never** `SetAttribute` / `SetNormalTexture` / rewrite `action` on the stock Blizzard button. That taints the action bar.

If the player disables dummy macros, empty-slot hiding returns. Document that they must then enable the client's “always show empty buttons” Edit Mode option (wording varies). Dummy macros are the default because they match player expectation.

---

## 4. Split the data model

### 4.1 Today

`CustomFlyoutsDB.flyouts[i]` is both **definition** and **placement**:

- contents: `slots`, `selected`, `capacity`, `useOnSelect`, `keepOpen`, `remainOpen`, …
- appearance: sizes, styles, colours, arrows
- placement: `x`, `y` (normalised screen) and optional `dock` / `dockAction`

There are at most ten launchers, each with a dedicated `CustomFlyoutsMainN` frame created at load (`Buttons.lua:CreateButtons`).

### 4.2 Target

Three tables, schema 3 (bump `version`; refuse unknown future schemas the way `Model.Migrate` already does):

```lua
-- Catalog. Stable IDs. Not bound to a screen position or a bar slot.
flyouts = {
  [fid] = {
    fid, name, enabled, slots, selected, capacity, direction, -- direction may be overridden by the host bar
    useOnSelect, keepOpen, remainOpen, appearance...
  }
}

-- Occupancy. Action slot index -> catalog id.
-- Slot index is what GetActionInfo / PlaceAction / PickupAction use (1 .. 12*numBars).
placements = {
  [btnSlotIndex] = fid,  -- example: [3] = "f1", [49] = "f1"  (two copies of the same flyout)
}

-- Optional: keep floating launchers for one release as a migration path.
floaters = { [fid] = { x, y } }  -- omit once floating is retired
```

`fid` should stay the existing `'f'..i` or become a durable string. Do **not** key placements by `ActionButton3` (frame name). Frame names collide across pages. Slot 1 and slot 13 both render on `ActionButton1`.

Per-character is already how this addon saves. If you later want spec-specific bars, store `placements` under spec index; Forever exposes spec change via `PLAYER_SPECIALIZATION_CHANGED`. Start with one map per character unless you have a spec UI already.

### 4.3 Migration from schema 2

- `flyouts[i]` contents/appearance → catalog entry `fid`.
- If `dock` + `dockAction` are valid and the slot is still empty or already holds your dummy: `placements[dockAction] = fid`.
- Floating `x,y` with no dock: either keep a floater for that fid, or leave it in the catalog only (player re-places it). Recommend **one release of dual-mode** so existing characters do not lose HUD buttons overnight.
- `count` / `enabled`: catalog visibility, not “number of overlay frames”. Overlays are created lazily per occupied slot.

Undo, backup, and `CustomFlyoutsBackup` already exist. Run the schema bump through the same backup-on-migrate path.

---

## 5. Map slot index → stock button frame

You already have a partial map in `Docking.lua` (`prefixes`). Occupied-slot launchers need the **action index**, not only the visible name.

Forever ships `ActionButtonUtil.GetPageForSlot(btnSlotIndex)` (Blizzard_ActionBar). Use it.

```
btnSlotIndex 1..12   -> ActionButton1..12     page 1, no bonusbar
btnSlotIndex 13..24  -> ActionButton1..12     page 2
btnSlotIndex 25..36  -> MultiBarRight 1..12
btnSlotIndex 37..48  -> MultiBarLeft 1..12
btnSlotIndex 49..60  -> MultiBarBottomRight
btnSlotIndex 61..72  -> MultiBarBottomLeft
btnSlotIndex 73..84  -> ActionButton1..12     bonusbar:1  (e.g. druid cat)
... stance pages ...
btnSlotIndex 145..   -> MultiBar5/6/7
```

Exact ranges must be confirmed live with `ActionButtonUtil.GetPageForSlot` and `/fstack`; do not hard-code a Retail table. `NUM_ACTIONBAR_BUTTONS` is 12.

```lua
local btnNum = btnSlotIndex % 12
if btnNum == 0 then btnNum = 12 end
local barPage = ActionButtonUtil.GetPageForSlot(btnSlotIndex)
local frameName = barMeta[barPage].buttonPrefix .. btnNum  -- "ActionButton3"
local stock = _G[frameName]
```

**Paging rule:** several overlays may share one parent frame. Only one is shown at a time:

```lua
-- examples; verify each bar's driver on this client
-- page 1 main:  "[vehicleui] hide; [overridebar] hide; [possessbar] hide; [bar:1,nobonusbar:1,nobonusbar:2,nobonusbar:3,nobonusbar:4,nobonusbar:5] show; hide"
-- page 2 main:  "[bar:2] show; hide"
-- extra bars:   no page driver; they hide when the parent bar hides
RegisterStateDriver(overlay, "visibility", driver)
```

Parenting to the stock button already hides you when that bar is hidden. The driver is required when *the same frame* is reused for another slot.

Skip vehicle, override, extra-action, and pet/stance *chrome* unless you explicitly support those slot ranges. Custom Flyouts 1.9 already excludes them; keep that exclusion until tested.

`GetActionInfo` / `HasAction` / `PlaceAction` take **slot index**, not frame. `button.action` on a paged main-bar button is the *currently shown* slot. When you save occupancy, save the slot you `PlaceAction`'d, not `ActionButton3.action` after the player pages away.

---

## 6. Occupancy: one dummy macro, many slots

### 6.1 Create once

```lua
-- character or account macro; account is enough. One is enough for every occupied slot.
local NAME = "CFPLACE"          -- unique, short, sorts last; document it
local BODY = "-- Custom Flyouts placeholder. Holds a bar slot. Safe to delete if you uninstall."

if GetMacroIndexByName(NAME) == 0 then
  CreateMacro(NAME, "INV_Misc_QuestionMark", BODY)  -- 4th arg true = character; false = account
end
```

Forever: `CreateMacro` / `EditMacro` / `DeleteMacro` are **combat-restricted**. Never call them in lockdown. If `PLAYER_LOGIN` fires in combat, queue until `PLAYER_REGEN_ENABLED` (you already defer init that way).

Macro cap: one dummy + one temporary cursor proxy (next section) is two slots. Fail closed if `CreateMacro` returns nil; tell the player their macro list is full.

### 6.2 Put it in a slot

```lua
PickupMacro(NAME)           -- or PickupMacro(index)
PlaceAction(btnSlotIndex)   -- combat-restricted
ClearCursor()               -- if anything remains
```

`PlaceAction` clobbers whatever was in the slot and puts the previous occupant on the cursor. If you are *replacing* a flyout with a flyout, restore the previous catalog id onto the cursor as the proxy (section 7). If you are occupying an empty slot, the cursor should be empty afterwards.

Set a semaphore (`thatWasMe = true`) around your own `PlaceAction` / `CreateMacro` so `ACTIONBAR_SLOT_CHANGED` and `UPDATE_MACROS` do not treat your write as a player drop.

### 6.3 Detect occupancy

```lua
local type, id = GetActionInfo(btnSlotIndex)
-- type == "macro" and GetMacroInfo(id) == NAME
```

`issecretvalue` the returns before comparing (Forever secret rules; you already wrap this in `API.Public` / `API.Call`). If unreadable, fail closed: do not assume empty, do not assume yours.

### 6.4 Remove occupancy

```lua
PickupAction(btnSlotIndex)
ClearCursor()  -- discard the dummy; do not leave it on the pointer
```

Only do this when *you* are vacating the slot. If the player dropped a real spell onto the overlay, `PlaceAction` of *their* cursor into the slot is what they wanted; you only hide/disable the overlay and forget `placements[slot]`.

### 6.5 Why not skip the dummy?

Without it, `HasAction` is false. Forever (and Classic-family UI) hide empty buttons unless Edit Mode forces the grid. Overlay-only docking already suffers this; the dummy is the fix. It also makes `/cast` action-bar scanners, “empty slot” glow, and pickup-from-bar consistent.

---

## 7. Cursor proxy: how a flyout is dragged

The dummy is *occupancy*. It is the same in every slot, so it cannot encode *which* flyout. The **cursor** needs a second macro whose body is the catalog id.

### 7.1 Pickup from catalog (or from an existing overlay)

```lua
local PROXY = "CFPROXY"
local body = tostring(fid)          -- "f3"  — never executable
local icon = flyoutIcon or "INV_Misc_QuestionMark"

-- create or EditMacro(PROXY, PROXY, icon, body)
PickupMacro(PROXY)
```

Blizzard's action bars accept a macro drop natively. You do not hook every stock `OnReceiveDrag`. You watch `ACTIONBAR_SLOT_CHANGED`.

Body is data, not a script. Do not put `/cast` in the proxy. If the player somehow clicks it before you replace it, nothing happens.

### 7.2 Drop onto a bar

Sequence (all out of combat):

1. `ACTIONBAR_SLOT_CHANGED(slot)` fires.
2. `GetActionInfo(slot)` is `macro` with index = proxy.
3. Read body → `fid`. Validate against catalog.
4. `placements[slot] = fid`.
5. `PlaceAction` the **dummy** into that slot (replaces the proxy).
6. `DeleteMacro(PROXY)` or leave it until the next pickup; if you delete, delay one frame so you do not yank it off a slot that has not been rewritten yet. If the proxy is still on the cursor (user cancelled), do not delete.
7. Create or enable the overlay for `slot` (section 8).

If the overlay already exists on that slot and is receiving the drop itself (`OnReceiveDrag`), skip the stock slot entirely: read `fid` from the proxy, update placement, `PlaceAction` dummy, never let the proxy remain as the slot's action.

### 7.3 Pickup from an overlay

Respect `C_CVar.GetCVar("lockActionBars")`. If locked, require a modifier (`IsModifierKeyDown` / Shift, matching the client). Then:

1. Remember `fid` and `slot`.
2. Forget placement; disable overlay; `PickupAction` + `ClearCursor` to remove dummy.
3. Recreate proxy with that `fid` and `PickupMacro`.
4. If something else was already on the cursor (swap), occupy *this* slot with that something (native drop) or with the other flyout.

Combat: abort. Do not pickup.

### 7.4 User chucks the proxy (right-click clear)

`CURSOR_CHANGED` and `ACTIONBAR_SLOT_CHANGED` order is not guaranteed. Defer proxy deletion by ~1s. If it is still on the cursor, keep it. If it is on a bar, the slot handler already converted it. If it is nowhere, `DeleteMacro(PROXY)`.

### 7.5 `UPDATE_MACROS`

Your `CreateMacro` / `EditMacro` / `DeleteMacro` all fire this. You already `Apply()` on `UPDATE_MACROS` for player macros. Gate it:

```lua
if thatWasMe then thatWasMe = nil; return end
-- else: player edited a real macro; re-resolve assignments as you do now
```

---

## 8. Overlay frame (the launcher)

### 8.1 Templates

XML virtual button:

```xml
<Button name="CustomFlyoutsLauncherTemplate" virtual="true"
        inherits="ActionButtonTemplate, SecureActionButtonTemplate"/>
```

Lua:

```lua
local name = "CustomFlyoutsLauncher"..btnSlotIndex   -- MUST be global: _G[name] = overlay
local overlay = CreateFrame("CheckButton", name, stockButton, "CustomFlyoutsLauncherTemplate")
overlay:SetAllPoints(stockButton)
SecureHandler_OnLoad(overlay)
```

Why `ActionButtonTemplate`:

- Native icon, cooldown, count, pushed/highlight, flyout arrow (`FlyoutButtonTemplate` is in the inherit chain).
- `ButtonStateBehaviorMixin.OnLoad` + `FlyoutButtonMixin` for open-state arrow rotation.

Why a **global name**: `SetOverrideBindingClick(overlay, true, key, overlay:GetName(), mouseButton)` requires a name in `_G`.

Do **not** reuse the ten `CustomFlyoutsMainN` frames as overlays. Those are UIParent children with independent size. Overlays are 1:1 with occupied slots and sized by the parent.

### 8.2 One overlay per slot, not per flyout

```lua
launchers[btnSlotIndex] = overlay
```

Lazy-create on first occupy. On vacate: `RegisterForClicks()` empty, `ClearOverrideBindings`, `Hide` / `Disable`, keep the frame for reuse (creating protected frames in combat is impossible).

The same `fid` on slots 3 and 49 is two overlays, two dummy macros (same macro id in two slots is legal), two keybind thieves. They share catalog data. `selected` is currently per-flyout. Decide:

- **Shared selection** (current): both slots show the same remembered action. Simplest. Matches “the flyout has a selected entry”.
- **Per-placement selection**: `placements[slot] = { fid, selectedUid }`. Better for two copies used as two loadouts. Recommend this if copies are a selling point.

### 8.3 Native flyout arrow

`ActionButtonTemplate` includes `FlyoutButtonMixin`. Override:

```lua
function overlay:IsPopupOpen()
  return self.menu and self.menu:IsShown()
end
function overlay:ClearPopup()
  -- no-op: do not reparent your menu away; you own it
end
function overlay:GetPopupDirection()
  -- prefer the host bar's GetSpellFlyoutDirection if present
  -- else saved flyout.direction
end
```

Call `UpdateArrowShown`, `UpdateArrowPosition`, `UpdateArrowRotation` after layout and when the menu opens/closes. You can retire custom arrow textures for **bar launchers** and keep them only for floating launchers, or map your Style & arrows settings onto the mixin’s arrow. Do not fight the mixin and your own arrow on the same button.

### 8.4 Hide the dummy underneath

The overlay is opaque and `SetAllPoints`. That is usually enough. Do not Hide the parent's Icon from Lua (taint / combat). If the dummy's hotkey font bleeds, raise the overlay frame level (`stock:GetFrameLevel()+5`) and draw your own hotkey from the stolen binding.

Block Blizzard's attempts to paint the dummy's icon onto *your* overlay if you mix in `BaseActionButtonMixin` and it calls `SetTexture` from `self.action`. Override `UpdateButtonArt` / icon updates to use the *selected assignment's* icon, not `GetActionTexture(slot)`.

### 8.5 Clicks

```lua
overlay:RegisterForClicks("AnyDown", "AnyUp")  -- honour ActionButtonUseKeyDown via SecureActionButton
overlay:RegisterForDrag("LeftButton")
overlay:SetAttribute("useOnKeyDown", GetCVarBool("ActionButtonUseKeyDown")) -- or leave default
```

When the cursor is *occupied*, disable clicks (`RegisterForClicks()` with no buttons) so the drop hits `OnReceiveDrag` instead of firing the secure action. Re-enable on `CURSOR_CHANGED` empty. This is protected; queue in combat.

Reuse your existing secure contract:

- `type1` / `spell` / `item` / `macro` / `macrotext` on the launcher = remembered selection (`Bind` in `Buttons.lua`).
- `SecureHandlerWrapScript` PreClick for right-click open (`MAIN_PRE`).
- Entry buttons keep `SELECT_PRE` / `SELECT_POST` copying attributes onto the launcher via `GetFrameRef("main")`.

`GetFrameRef("main")` today points at `CustomFlyoutsMainN`. Point it at **this overlay**. If you share one menu among overlays, `SetFrameRef` on each entry must be updated when the menu is opened from overlay A vs B (do that in the secure opener by setting refs from the launching overlay). Simpler: **one menu frame per overlay**, as you do now per flyout, cloned per placement. Heavier on frames; trivial secure refs. Shared menu is fewer frames but every opener script must re-parent and re-ref in the restricted environment.

Recommendation: **menu-per-overlay** for v1 of this conversion. You already allocate 10×12 secure buttons;  the extra cost is N placements, not 10.

### 8.6 Open / close in combat

Menus are protected. Show/Hide must happen in secure handlers (you already do this in `TOGGLE` / `SELECT_POST`). Keep that. Insecure `OnShow` may still refresh visuals.

`keepOpen` / `remainOpen` attributes stay on the menu. Cross-overlay “close others unless remainOpen” needs each overlay's menu in `SetFrameRef("menu"..i)` — same pattern as today's ten menus. If placements are unbounded, cap refs (e.g. 24) or use a secure header that iterates children. Unbounded `for i=1,10` will not scale; switch the closer to a header-owned list.

---

## 9. Steal the slot's keybind

Stock bindings fire the **stock button**, which would run the dummy macro.

```lua
-- btnYafName is the keybinding command, often different from the frame name.
-- Examples (verify on Forever):
--   ActionButton3            -> "ACTIONBUTTON3"
--   MultiBarBottomLeftButton1 -> "MULTIACTIONBAR1BUTTON1"
local command = string.upper(keybindNameFor(stockButton))
local keys = { GetBindingKey(command) }  -- may be 0..n keys

for _, key in ipairs(keys) do
  SetOverrideBindingClick(overlay, true --[[priority]], key, overlay:GetName(), "LeftButton")
end
overlay.HotKey:SetText(keys[1] or "")
```

Call this on occupy, on `UPDATE_BINDINGS`, and when the overlay is shown. `ClearOverrideBindings(overlay)` on vacate. Combat-restricted.

LeftButton should already be bound to the remembered action (`type1`). If you want the bar key to *open* instead of cast, map the override to a reserved mouse button (`Button8`) and assign that button's secure attribute to the opener script — same trick as using extra mouse buttons as named clickers. Expose it as “Bar key: use selected action / open flyout”.

Do not unbind the stock command. Override sits on top while the overlay exists. When the overlay hides (wrong page), overrides on a hidden owner may still apply — **clear or rebind on visibility**, or bind only while shown. Test paging: page 1 flyout on ActionButton1 vs page 2 flyout on the same frame must not keep page 1's override active.

Modifier extras (Shift-keybind opens, etc.) are optional. If you add them, never steal another overlay's *primary* key, and honour “do not clobber existing bindings” for non-empty foreign actions.

---

## 10. Events (replace docking's heuristic)

| Event | Role |
| --- | --- |
| `ACTIONBAR_SLOT_CHANGED` | Occupancy source of truth. Proxy landed? Dummy still there? Foreign action replaced you? Empty? |
| `ACTIONBAR_PAGE_CHANGED` / `UPDATE_BONUS_ACTIONBAR` | Visibility drivers should handle this; still refresh icons. |
| `UPDATE_BINDINGS` | Re-steal keys. |
| `CURSOR_CHANGED` | Enable/disable overlay clicks; delayed proxy cleanup. |
| `UPDATE_MACROS` | Ignore if you caused it; else re-resolve assignment macros. |
| `PLAYER_REGEN_ENABLED` | Flush queued PlaceAction / CreateMacro / SetAttribute / CreateFrame. |
| `PLAYER_SPECIALIZATION_CHANGED` | If placements are per-spec; also spellbook rebuild (you already Apply). |
| `EDIT_MODE_LAYOUTS_UPDATED` | Bars moved; overlays are parented, should follow. Re-run keybinds. |

On `ACTIONBAR_SLOT_CHANGED(slot)`:

```
if semaphore then ignore
elseif slot has proxy macro → convert to dummy + overlay
elseif slot has dummy and placements[slot] → ok (no-op)
elseif slot has dummy and no placement → leftover; PickupAction+Clear
elseif slot empty or foreign action then
    if placements[slot] then forget + disable overlay
    -- leftover dummy: already gone if foreign action replaced it
end
```

Do not fight the player dropping a spell on “your” slot. That is how they remove a flyout without opening settings.

---

## 11. Combat and Forever secrets

Already true for this addon; occupied slots add more protected calls.

**Must be out of combat**

- `CreateFrame` of protected templates
- `SetAttribute`, `SetFrameRef`, `WrapScript`, `RegisterForClicks`, `RegisterForDrag`
- `Show`/`Hide`/`SetParent`/`SetPoint`/`SetSize` on protected frames (drivers are the combat-safe path)
- `CreateMacro` / `EditMacro` / `DeleteMacro`
- `PickupAction` / `PlaceAction` / `PickupMacro`
- `SetOverrideBindingClick` / `ClearOverrideBindings`

**Allowed in combat (insecure, visual)**

- Icon / glow / count / cooldown textures on your overlay (not Show/Hide of the overlay)
- `C_Spell.IsActiveSpell` → `SetAlphaFromBoolean` (you already do this)
- Tooltips

**Secrets**

- `issecretvalue` before using `GetActionInfo`, `HasAction`, item counts, `IsActiveSpell` comparisons
- Fail closed on unreadables
- Do not wrap `GameTooltip.AddLine`

**Taint**

- Do not hook `PickupAction` / `PlaceAction` globally
- Do not modify stock button attributes
- Additive `hooksecurefunc` on Show/OnSizeChanged of bars is what docking already does; keep it additive

If a combat-start happens mid-drag: cancel, leave previous occupancy intact (same as current MOVE cancel).

---

## 12. What you keep vs rewrite

### Keep (almost as-is)

- Assignment identity (`uid`, spell base id, item id, macro fingerprint, mount id, pet GUID)
- `Resolve` / `Bind` / `SELECT_PRE` / `SELECT_POST`
- `useOnSelect`, `keepOpen`, `remainOpen`, right-click open
- Edit-flyouts content editing (drop onto *menu* slots)
- Options pages for a flyout's contents and appearance
- Spellbook highlight post-hook — **still required**. Occupying a slot with a dummy does **not** make Blizzard consider the selected spell “on a bar”. `C_ActionBar` will see a macro, not the spell. Keep `Spellbook.lua`.
- Secret-safe API wrappers
- Cooldown / glow / count painting (or replace with native ActionButton updates if you inherit the template fully)

### Rewrite

- `CreateButtons` allocating ten UIParent launchers as the only launchers
- `Layout` screen-coordinate placement as the primary HUD
- `Docking.lua` snap-to-empty-slot as the way to “put it on a bar”
- MOVE mode for bar-placed launchers (native drag replaces it)
- Visibility driver that only hides on bonusbar instead of using the slot's own page

### Catalog UI you must add

Settings currently *is* the catalog, but there is no drag handle that the action bar will accept. Add:

- A row per flyout with `RegisterForDrag("LeftButton")` → proxy pickup
- Tooltip: “Drag to an action bar”
- Optional: click a slot in an in-addon “placement” picker as a fallback for users who cannot drag (accessibility)

Do not require `/cfly` to place buttons.

---

## 13. Suggested dual-mode for one major version

Ship **both** until migration is proven:

1. **Catalog + bar occupancy** (new default for new characters).
2. **Floating launchers** (existing `x,y`) still created for flyouts that have no placement and `enabled`.

Settings copy: “Drag this flyout to an action bar. Floating buttons remain until you do.”  
When a fid gains a placement, hide its floater (`RegisterStateDriver` hide). When the last placement of that fid is removed, restore the floater or leave it in the catalog only — pick one and document it.

After a release of live use, retire floaters and MOVE/snap.

---

## 14. Implementation sequence

Do not land this as one undifferentiated patch.

1. **Schema 3** + migrate dock → `placements[dockAction]`; keep floaters.
2. **Dummy macro** helpers: create, detect, put, clear, semaphore. Unit-test with your existing mock (`HasAction`, `GetActionInfo`).
3. **Slot→frame map** + visibility drivers. Overlay that only covers and paints, no clicks yet. Confirm paging/stance/hide-empty.
4. **Proxy pickup** from a settings row. `ACTIONBAR_SLOT_CHANGED` convert proxy → dummy + overlay.
5. **Secure Bind** of selected action onto the overlay. Hardware-click cast in and out of combat.
6. **Menu** parented to overlay; arrow mixin; existing SELECT_PRE/POST; keepOpen/remainOpen.
7. **Keybind steal** + `UPDATE_BINDINGS` + page-switch override hygiene.
8. **OnDragStart** pickup; drop-on-occupied-slot swap; foreign action replaces flyout.
9. Retire snap-to-empty as the documented way to dock. Hide MOVE handles for placed launchers.
10. Live checklist below. Then consider dropping floaters.

Each step must be combat-queued and secret-safe before the next.

---

## 15. Live test matrix (blocking)

Record `GetBuildInfo()`, locale, class, `ActionButtonUseKeyDown`, `lockActionBars`.

**Occupancy**

- [ ] Drop flyout on empty extra-bar slot. Slot stays visible when empty buttons are hidden. `HasAction` true. Dummy in Macros window.
- [ ] Reload / relog: overlay and dummy still there; selection remembered.
- [ ] Delete dummy by hand: overlay disables; tell the user or restore dummy out of combat.
- [ ] Macro list full: placement refuses with a message; no half-written slot.

**Paging / forms**

- [ ] Place on main bar page 1. Page 2 empty. Overlay hidden on page 2; page 2 keybind is not stolen.
- [ ] Place a *different* flyout on page 2 same physical button. Each page shows the right flyout.
- [ ] Druid/warrior bonusbar slots: occupancy on the form page does not leak onto the human page.

**Clicks**

- [ ] Left click casts selected action only.
- [ ] Arrow / right-click toggles menu; no cast.
- [ ] Entry click updates selection and (if configured) uses the action. Combat: no `ADDON_ACTION_BLOCKED`.
- [ ] Keybind on that slot matches left-click. Change the key in Key Bindings; overlay follows.
- [ ] `ActionButtonUseKeyDown` on and off: one fire per press, not two.

**Drag**

- [ ] Pickup flyout from bar with lockActionBars on (needs modifier) and off.
- [ ] Drop onto another empty slot; old slot empty; dummy not left behind.
- [ ] Drop onto a spell: spell returns to cursor or occupies old slot per native swap; no duplicate dummies.
- [ ] Drop a spell onto a flyout slot: flyout on cursor, spell in slot, overlay gone.
- [ ] Combat during drag: previous occupancy intact.

**Copies**

- [ ] Same flyout on two bars. Both work. Selection policy matches the decision in 8.2.

**Uninstall**

- [ ] Document: delete the dummy macro to clean leftover slot icons after removing the addon.

---

## 16. Pitfalls (read before coding)

1. **Frame name ≠ slot index.** `ActionButton1` is many slots. Key placements by slot.
2. **Do not SetAttribute on Blizzard action buttons.** Overlay only.
3. **Do not Hide stock buttons** to “replace” them.
4. **Dummy and proxy are different macros.** Same macro for both and you cannot tell occupancy from a mid-drag cursor.
5. **`GetMacroIndexByName` returns 0, not nil**, when missing.
6. **`GetBindingAction` returns `""`, not nil**, when unbound.
7. **`PlaceAction` / `PickupAction` in combat** = error. Queue.
8. **Creating the overlay in combat** = error. Pre-create a pool, or wait.
9. **Override bindings persist** if you forget to clear when hiding for page change.
10. **Spellbook “not on bar” glow** will still fire; dummy is a macro. Keep your post-hook.
11. **Parenting overlay to a replacement bar frame** (non-Blizzard bars): out of scope unless you add an explicit compatibility layer. Detect missing `_G[name]` and skip.
12. **Icon of dummy leaking** through mixin `Update` using `self.action`. Paint from catalog, not from `GetActionTexture`.
13. **Shared `selected` across copies** surprising players who wanted two loadouts. Decide before freeze.
14. **Ten-ref closer** (`for i=1,10`) breaks when placements > 10. Replace before allowing unbounded copies.
15. **TOC / Bindings.xml** changes need a full client restart, not `/reload`.

---

## 17. API surface you will actually call

Confirm each with `/api` or `C_EventUtils.IsEventValid` on the target build.

| API | Use |
| --- | --- |
| `CreateMacro` / `EditMacro` / `DeleteMacro` / `GetMacroInfo` / `GetMacroIndexByName` / `PickupMacro` | dummy + proxy |
| `PlaceAction` / `PickupAction` / `GetActionInfo` / `HasAction` / `C_ActionBar.HasAction` | occupancy |
| `GetCursorInfo` / `ClearCursor` | drops |
| `ActionButtonUtil.GetPageForSlot` | slot → bar page |
| `GetBindingKey` / `SetOverrideBindingClick` / `ClearOverrideBindings` | steal keys |
| `RegisterStateDriver` | page / vehicle visibility |
| `SecureHandler_OnLoad` / `SetFrameRef` / `WrapScript` / `Execute` | existing secure menu |
| `CreateFrame(..., "ActionButtonTemplate,SecureActionButtonTemplate")` | overlay |
| `FlyoutButtonMixin` (`IsPopupOpen`, `GetPopupDirection`, arrow updates) | native arrow |
| `ButtonStateBehaviorMixin.OnLoad` | pressed/hover |
| `C_CVar.GetCVar("lockActionBars")` | pickup policy |
| `ACTIONBAR_SLOT_CHANGED`, `UPDATE_BINDINGS`, `CURSOR_CHANGED`, `UPDATE_MACROS` | events |

---

## 18. Player-facing copy (when you ship it)

Do not mention internals. Settings / tooltip:

- “Drag a flyout from this list onto an action bar.”
- “The bar slot holds the flyout. Its keybinding uses the selected action.”
- “If you uninstall, delete the Custom Flyouts placeholder macro so leftover icons disappear.”

Options that become obsolete for bar launchers: Main button size (size comes from the bar), Snap to Blizzard action bars, Move flyouts, Hold Shift to move. Keep them only while floaters exist.

---

## 19. Summary

Custom Flyouts already has a correct secure *menu* and a correct remembered-selection model. What it lacks is **occupancy of the action array**. Docking parents a frame to chrome; it does not `PlaceAction`.

The conversion is:

1. Catalog of flyout definitions.
2. `placements[actionSlot] = flyoutId`.
3. Dummy macro in that slot so the UI believes it is full.
4. Named overlay on the stock button that actually clicks, paints, opens, and steals the keybind.
5. Temporary proxy macro so the cursor can talk to Blizzard's drag-and-drop.

Everything else — selection, combat-safe Show/Hide, secrets, spellbook cosmetics — stays.

---

*Written against Custom Flyouts 1.15 (`Buttons.lua`, `Docking.lua`, `Model.lua`, `Core.lua`, `Spellbook.lua`) and Forever interface 16001. Confirm `ActionButtonUtil.GetPageForSlot` ranges and action-button template names on the live client before freezing slot maps.*
