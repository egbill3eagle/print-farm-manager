# Phase 7 — Bambu Lab AMS Auto-Mapping

> **Status: Proposed — do not implement until explicitly instructed.**
> 
> This section documents the design intent and the specific changes needed for Phase 7. Read it in full before starting implementation, then build only what is scoped here.

---

## Table of Contents

1. [Background](#1-background)
2. [Problem Statement](#2-problem-statement)
3. [Solution Design](#3-solution-design)
4. [Data Concepts](#4-data-concepts)
5. [System Changes](#5-system-changes)
6. [Implementation Details](#6-implementation-details)
7. [Database Changes](#7-database-changes)
8. [New npm Dependencies](#8-new-npm-dependencies)
9. [API Endpoints](#9-api-endpoints)
10. [UI Changes](#10-ui-changes)
11. [What NOT to Build in Phase 7](#11-what-not-to-build-in-phase-7)
12. [Phase 7 Acceptance Criteria](#12-phase-7-acceptance-criteria)

---

## 1. Background

Phase 6D introduced OctoPrint support, completing the driver abstraction layer for Prusa, Bambu Lab, Elegoo, Klipper, and OctoPrint printers.

**Phase 6B (Bambu Lab)** added:
- Full `.3mf` file support (Bambu printers require `.3mf`, not plain `.gcode`)
- AMS (Automatic Material System) slot detection via MQTT
- Per-gcode AMS slot assignment in the upload form
- Live AMS state queries (`getAmsSlots()`) returning loaded tray type + color for each slot plus external spool

This Phase 7 enhancement builds on that foundation by automating the AMS slot selection. Instead of an operator manually picking which slot to use, the system:

1. **Parses the `.3mf` file** to extract declared filament materials and colors
2. **Queries the printer's live AMS state** to see what is currently loaded
3. **Automatically matches** declared materials → available slots
4. **Updates the MQTT payload** (`ams_mapping` array) to route each filament color to the correct physical slot
5. **Surfaces the mapping** to the operator for confirmation before dispatch

This eliminates the friction of "I need PLA blue, but which slot is it in?" — the system answers that question by examining what the `.3mf` file expects and what the printer actually has loaded.

---

## 2. Problem Statement

### Current Workflow (Phase 6B)

1. Operator uploads a `.3mf` file (e.g., a multi-color print needing grey PETG and red PLA)
2. System queries printer AMS: slot 0 = grey PETG, slot 1 = red PLA, slot 2 = empty
3. Operator sees AMS slot dropdown in the form and must manually select slot 0
4. Upload proceeds with `ams_slot: 0` hardcoded in the `gcodes` table
5. **Problem:** If operator loads filament into different slots later (grey PETG moves to slot 2, red PLA moves to slot 0), the stored `ams_slot: 0` now routes to the wrong material

### Issues

- **Fragility:** Operator must re-upload every time AMS configuration changes
- **Inflexibility:** Single slot assignment cannot handle multi-color prints (multiple filament types needed)
- **Manual coordination:** Operator must mentally map "what does this `.3mf` need?" to "what do I have loaded?"

### Phase 7 Solution

- Parse `.3mf` to extract per-filament-slot material type and color
- Query printer AMS to find matching material/color combinations
- Build a **material-to-slot mapping** that survives AMS configuration changes
- Store the **mapping criteria** (not the slot IDs), so queries are dynamic at dispatch time
- Show operator a clear preview: *"Print needs grey PETG (slot 1), red PLA (slot 2)."*

---

## 3. Solution Design

### 3.1 Parsing `.3mf` Files

`.3mf` is a ZIP archive. The relevant metadata lives in `Metadata/project_file.config` (XML) and `Metadata/slicer_settings.config` (Bambu Studio profile).

**Key fields in `Metadata/project_file.config` (simplified):**

```xml
<config>
  <setting key="filament_type_0">PLA</setting>
  <setting key="filament_type_1">PETG</setting>
  <setting key="filament_color_0">FF00FF</setting>  <!-- hex color, magenta -->
  <setting key="filament_color_1">808080</setting>  <!-- hex color, grey -->
  <setting key="nozzle_diameter">0.4</setting>
  ...
</config>
```

**Strategy:**

- Extract the ZIP, parse `Metadata/project_file.config` as XML
- Collect all `filament_type_N` and `filament_color_N` keys into a list of declared filaments
- Cross-reference with the print's actual usage (stored in `Metadata/plate_1.gcode` or slicer profile) to identify which slots are actually used
- Simplification for Phase 7: assume all declared filaments are used (conservative; operator can override later if needed)

### 3.2 Material/Color Matching Algorithm

**Input:**
- Declared filaments from `.3mf`: `[ { type: 'PLA', color: '#FF00FF' }, { type: 'PETG', color: '#808080' }, ... ]`
- Live AMS state from printer: `[ { slot: 0, type: 'PLA', color: '#FF00FF' }, { slot: 1, type: 'PETG', color: '#808080' }, { slot: -1, type: null, color: null } ]` (slot -1 = external spool)

**Output:**
- `[ { declared_index: 0, declared_type: 'PLA', declared_color: '#FF00FF', matched_slot: 0, match_confidence: 'exact' }, ... ]`

**Matching Logic (in order of preference):**

1. **Exact match** — find a slot where `type === declared_type AND color === declared_color` (case-insensitive hex, account for slight color variations)
2. **Type match** — find a slot where `type === declared_type` (ignore color; useful when color library is incomplete)
3. **No match** — flag as unmappable; operator must intervene or use external spool

**Match Confidence Levels:**
- `'exact'` — type + color both match
- `'type-only'` — type matches, color differs or unknown
- `'unmapped'` — no match found; must use external spool (slot -1) or fail

### 3.3 Mapping Storage

Instead of storing a single `ams_slot` in the `gcodes` table, store a **material mapping** that is evaluated at dispatch time:

```sql
CREATE TABLE IF NOT EXISTS gcode_ams_mappings (
  id                 INTEGER PRIMARY KEY AUTOINCREMENT,
  gcode_id           INTEGER NOT NULL REFERENCES gcodes(id),
  filament_slot_idx  INTEGER NOT NULL,  -- which slot in the print (0, 1, 2, ...)
  match_type         TEXT NOT NULL,     -- 'exact' | 'type-only' | 'unmapped'
  declared_material  TEXT NOT NULL,     -- 'PLA'
  declared_color     TEXT,              -- '#FF00FF' (may be NULL for type-only match)
  fallback_ams_slot  INTEGER,           -- if null, must resolve at dispatch time
  created_at         INTEGER NOT NULL,
  updated_at         INTEGER NOT NULL
);
```

**Example for a 2-color print:**

```
gcode_id=42, filament_slot_idx=0
  match_type='exact'
  declared_material='PLA'
  declared_color='#FF00FF'
  fallback_ams_slot=NULL  (will query printer at dispatch time)

gcode_id=42, filament_slot_idx=1
  match_type='exact'
  declared_material='PETG'
  declared_color='#808080'
  fallback_ams_slot=NULL  (will query printer at dispatch time)
```

At dispatch time, the scheduler queries the printer's current AMS state and resolves each mapping row to a physical slot number.

---

## 4. Data Concepts

### 4.1 Filament Declaration (from `.3mf`)

A `.3mf` file declares one or more filaments. Each has:
- **Material type:** `'PLA'`, `'PETG'`, `'ABS'`, `'TPU'`, etc.
- **Color:** hex string (`'#FF00FF'`) or a color name (varies by slicer; standardize to hex)
- **Index:** position in the filament array (0, 1, 2, ...)

### 4.2 AMS Slot State (from MQTT)

The printer continuously reports (via MQTT) the physical AMS state. Each slot has:
- **Slot number:** 0–3 (or 0–7 on larger AMS units)
- **Loaded material type:** `'PLA'`, `'PETG'`, etc., or `null` if empty
- **Loaded color:** hex string, or `null` if empty or unknown
- **External spool:** represented as slot `-1`

### 4.3 Material Matching Context

When dispatching a job with an auto-mapped gcode:

1. Query the gcode's AMS mapping rows (one per filament slot)
2. Query the printer's current AMS state
3. For each mapping row, find the slot in the current AMS state that matches the declared criteria
4. Build the `ams_mapping` MQTT payload: `[ matched_slot_0, matched_slot_1, ... ]`
5. If any mapping cannot be resolved (no match found), either:
   - Fall back to external spool (slot `-1`)
   - Block dispatch with an error: *"Declared PLA blue is not loaded in the AMS. Load it before printing."*

(Phase 7 defaults to **block dispatch**; Phase 8 could add a "use external spool" override.)

---

## 5. System Changes

### 5.1 New Files to Create

```
server/
├── gcode-parser/
│   ├── index.js               # .3mf parsing orchestrator
│   ├── 3mf-extractor.js       # ZIP extraction + XML parsing
│   └── material-matcher.js    # Matching algorithm
├── routes/
│   └── ams-mapping.js         # New: GET diagnostics + preview
└── tests/
    ├── 3mf-extractor.test.js
    ├── material-matcher.test.js
    └── ams-mapping.test.js

docs/
└── phase-7-ams-mapping.md     # Implementation guide
```

### 5.2 Changes to Existing Files

| File | Change | Scope |
|---|---|---|
| `server/db.js` | Add `gcode_ams_mappings` table | Schema migration (additive `ALTER TABLE`) |
| `server/drivers/bambu.js` | Update `uploadAndPrint()` to resolve mappings at dispatch time | Logic enhancement |
| `server/routes/gcodes.js` | Parse `.3mf` on upload; create AMS mapping rows | Upload handler |
| `server/routes/ams-mapping.js` | **NEW** — diagnostic endpoint for preview | Debugging/UI support |
| `client/src/pages/Projects.jsx` | Show AMS mapping preview before upload confirmation | UI enhancement |

---

## 6. Implementation Details

### 6.1 `.3mf` Extraction — `server/gcode-parser/3mf-extractor.js`

**Exports:**

```js
async function extractFilamentsFrom3mf(filePath) {
  // Unzip .3mf (which is a ZIP)
  // Parse Metadata/project_file.config (XML)
  // Return [ { index: 0, type: 'PLA', color: '#FF00FF' }, ... ]
}

module.exports = { extractFilamentsFrom3mf };
```

**Implementation notes:**

- Use the `unzipper` npm package (or `adm-zip` if already available) to extract the ZIP
- Parse XML with `xml2js` (or check if already in dependencies)
- Handle missing/malformed files gracefully — return `{ parse_failed: true, filaments: [] }`
- Cache parsed filaments in memory (keyed by gcode file hash or ID) to avoid re-parsing on every dispatch

**Color Handling:**

- Bambu Studio exports colors as 6-digit hex (e.g., `FF00FF`)
- Normalize to lowercase with `#` prefix: `#ff00ff`
- Handle color names (e.g., `"red"`, `"blue"`) by looking up against a standard color palette or returning `null` if unknown

### 6.2 Material Matching — `server/gcode-parser/material-matcher.js`

**Exports:**

```js
function matchFilamentsToAmsSlots(declaredFilaments, currentAmsState) {
  // declaredFilaments: [ { index, type, color }, ... ] from .3mf
  // currentAmsState: [ { slot, type, color }, ... ] from printer MQTT
  // Returns: [ { declared_index, declared_type, declared_color, matched_slot, confidence }, ... ]
}

module.exports = { matchFilamentsToAmsSlots };
```

**Matching Algorithm:**

```js
for (const declared of declaredFilaments) {
  let best = { slot: null, confidence: 'unmapped' };

  // First pass: exact match (type + color)
  for (const ams of currentAmsState) {
    if (typeMatch(ams.type, declared.type) && colorMatch(ams.color, declared.color)) {
      best = { slot: ams.slot, confidence: 'exact' };
      break;  // Prefer exact match; use first found
    }
  }

  // Second pass: type-only match (if no exact match found)
  if (best.confidence === 'unmapped') {
    for (const ams of currentAmsState) {
      if (typeMatch(ams.type, declared.type)) {
        best = { slot: ams.slot, confidence: 'type-only' };
        break;
      }
    }
  }

  results.push({
    declared_index: declared.index,
    declared_type: declared.type,
    declared_color: declared.color,
    matched_slot: best.slot,
    confidence: best.confidence,
  });
}

return results;
```

**Helper Functions:**

```js
function typeMatch(asmType, declaredType) {
  // Normalize to uppercase and compare
  // Handle abbreviations: 'PLA' === 'PLA', etc.
  return (asmType || '').toUpperCase() === declaredType.toUpperCase();
}

function colorMatch(asmColor, declaredColor) {
  // Normalize both to lowercase hex with # prefix
  // Allow small variations (e.g., #FF00FF vs #FE00FE) — tolerance of ~5% per channel
  const asmHex = normalizeHex(asmColor);
  const declaredHex = normalizeHex(declaredColor);
  
  if (!asmHex || !declaredHex) return false;  // Unknown colors
  
  const dist = hexDistance(asmHex, declaredHex);
  return dist < 15;  // Tolerance: ~5% per channel
}

function hexDistance(hex1, hex2) {
  // Parse RGB, compute Euclidean distance
  const [r1, g1, b1] = hexToRgb(hex1);
  const [r2, g2, b2] = hexToRgb(hex2);
  return Math.sqrt((r1 - r2) ** 2 + (g1 - g2) ** 2 + (b1 - b2) ** 2);
}
```

### 6.3 G-Code Upload — `server/routes/gcodes.js`

**Updated `POST /api/gcodes/upload` flow:**

Existing logic (Phase 6B):
1. Save file
2. Parse filename (regex) to extract model, parts_per_plate, etc.
3. Insert into `gcodes` table

**New logic (Phase 7):**

1. (unchanged) Save file
2. (unchanged) Parse filename
3. **NEW** — If file is `.3mf` and printer type is Bambu:
   - Extract filaments from `.3mf` → `[ { index, type, color }, ... ]`
   - Store in memory or session (not DB yet)
   - Return in response with `ams_preview: [ ... ]`
4. (unchanged) Insert into `gcodes` table
5. **NEW** — For each declared filament:
   - Insert into `gcode_ams_mappings` table with `match_type`, `declared_material`, `declared_color`, `fallback_ams_slot = NULL`

**Response shape (unchanged, with new field):**

```json
{
  "success": true,
  "gcode": {
    "id": 42,
    "part_id": 10,
    "printer_model": "x1c",
    "filename": "benchy_x1c.3mf",
    "created_at": 1234567890
  },
  "ams_preview": [
    {
      "filament_slot": 0,
      "declared_type": "PLA",
      "declared_color": "#ff00ff",
      "note": "No matching material loaded. Load PLA magenta before printing."
    },
    {
      "filament_slot": 1,
      "declared_type": "PETG",
      "declared_color": "#808080",
      "note": "Exact match found in AMS slot 2."
    }
  ]
}
```

### 6.4 Dispatch Resolution — `server/drivers/bambu.js`

**Update `uploadAndPrint(printer, gcodeFullPath, filename, options)`:**

Before Phase 7:
- `options.amsSlot` was a single slot number (or external spool)
- Directly pass to MQTT `ams_mapping: [ amsSlot ]` (for single-color prints)

**After Phase 7:**

```js
async function uploadAndPrint(printer, gcodeFullPath, filename, options = {}) {
  const { gcode_id, ams_mappings } = options;
  
  // If ams_mappings provided (Phase 7 auto-mapped gcodes):
  if (ams_mappings && ams_mappings.length > 0) {
    const currentAmsState = await getAmsSlots(printer);
    const resolved = resolveAmsMappings(ams_mappings, currentAmsState);
    
    if (resolved.some(m => m.resolved_slot === null)) {
      throw new Error(
        `Cannot dispatch: unmappable filaments. ` +
        `${resolved.filter(m => m.resolved_slot === null).map(m => m.declared_type).join(', ')} ` +
        `not found in AMS. Load the required materials and retry.`
      );
    }
    
    options.ams_mapping = resolved.map(m => m.resolved_slot);
  }
  
  // ... rest of existing upload logic ...
}

function resolveAmsMappings(ams_mappings, currentAmsState) {
  // ams_mappings: [ { declared_material, declared_color, match_type }, ... ]
  // currentAmsState: [ { slot, type, color }, ... ]
  // Returns: [ { declared_material, resolved_slot }, ... ]
  
  const results = [];
  for (const mapping of ams_mappings) {
    let resolved_slot = null;
    
    // Re-run matching logic with current AMS state
    const declared = { type: mapping.declared_material, color: mapping.declared_color };
    const match = matchFilamentsToAmsSlots([declared], currentAmsState)[0];
    
    if (match.matched_slot !== null) {
      resolved_slot = match.matched_slot;
    } else if (mapping.match_type === 'exact' || mapping.match_type === 'type-only') {
      // If mapping specifies a confidence level, we could fall back to external spool here
      // Phase 7: strict mode — fail instead
      resolved_slot = null;
    }
    
    results.push({ declared_material: mapping.declared_material, resolved_slot });
  }
  return results;
}
```

### 6.5 Diagnostic Endpoint — `server/routes/ams-mapping.js` (NEW)

Supports UI preview + debugging.

**`GET /api/ams-mapping/preview?gcode_id=42&printer_id=5`**

Returns what the current AMS mapping would resolve to, given a gcode and printer.

**Response:**

```json
{
  "gcode_id": 42,
  "printer_id": 5,
  "printer_name": "X1C_01",
  "current_ams_state": [
    { "slot": 0, "type": "PLA", "color": "#ff00ff" },
    { "slot": 1, "type": "PETG", "color": "#808080" },
    { "slot": -1, "type": null, "color": null }
  ],
  "mappings": [
    {
      "filament_slot": 0,
      "declared_type": "PLA",
      "declared_color": "#ff00ff",
      "match_type": "exact",
      "resolved_ams_slot": 0,
      "status": "OK"
    },
    {
      "filament_slot": 1,
      "declared_type": "PETG",
      "declared_color": "#808080",
      "match_type": "exact",
      "resolved_ams_slot": 1,
      "status": "OK"
    }
  ],
  "ready_to_dispatch": true,
  "warnings": []
}
```

---

## 7. Database Changes

### 7.1 New Table: `gcode_ams_mappings`

```sql
CREATE TABLE IF NOT EXISTS gcode_ams_mappings (
  id                 INTEGER PRIMARY KEY AUTOINCREMENT,
  gcode_id           INTEGER NOT NULL REFERENCES gcodes(id) ON DELETE CASCADE,
  filament_slot_idx  INTEGER NOT NULL,  -- index in the print (0, 1, 2, ...)
  match_type         TEXT NOT NULL,     -- 'exact' | 'type-only' | 'unmapped'
  declared_material  TEXT NOT NULL,     -- e.g., 'PLA', 'PETG'
  declared_color     TEXT,              -- hex color e.g., '#FF00FF' (may be NULL)
  created_at         INTEGER NOT NULL,
  updated_at         INTEGER NOT NULL
);
```

**Uniqueness:** `UNIQUE(gcode_id, filament_slot_idx)` — one mapping row per filament slot per gcode.

**Notes:**

- `gcode_id` NOT NULL — orphaned mappings are cleaned up when a gcode is deleted
- `match_type` determines fallback behavior at dispatch time (Phase 7: strict; Phase 8+: could add a user preference)
- No `fallback_ams_slot` column — phase 7 resolves slots dynamically at dispatch time from the printer's current AMS state

### 7.2 Migration

Run at server startup in `db.js`:

```js
// Create the new table
db.exec(`
  CREATE TABLE IF NOT EXISTS gcode_ams_mappings (
    id                 INTEGER PRIMARY KEY AUTOINCREMENT,
    gcode_id           INTEGER NOT NULL REFERENCES gcodes(id) ON DELETE CASCADE,
    filament_slot_idx  INTEGER NOT NULL,
    match_type         TEXT NOT NULL,
    declared_material  TEXT NOT NULL,
    declared_color     TEXT,
    created_at         INTEGER NOT NULL,
    updated_at         INTEGER NOT NULL,
    UNIQUE(gcode_id, filament_slot_idx)
  );
`);
```

---

## 8. New npm Dependencies

| Package | Version | Purpose |
|---|---|---|
| `unzipper` | `^0.10.14` | Extract `.3mf` (ZIP) archives |
| `xml2js` | `^0.6.2` | Parse XML config files from `.3mf` |

Check if these are already in `package.json` before adding. If using a different ZIP/XML library, adjust accordingly.

```bash
npm install unzipper xml2js
```

---

## 9. API Endpoints

### 9.1 GET /api/ams-mapping/preview

**Query params:**
- `gcode_id` (required, integer)
- `printer_id` (required, integer)

**Response (200):**
```json
{
  "gcode_id": 42,
  "printer_id": 5,
  "printer_name": "X1C_01",
  "current_ams_state": [ ... ],
  "mappings": [ ... ],
  "ready_to_dispatch": true,
  "warnings": [ ]
}
```

**Response (400):**
- Missing or invalid `gcode_id` or `printer_id`

**Response (404):**
- Gcode or printer not found
- Gcode has no AMS mappings (not a Bambu `.3mf` print)

---

## 10. UI Changes

### 10.1 G-Code Upload Panel — `client/src/pages/Projects.jsx`

**During file upload (multipart):**

After the server returns the gcode record + `ams_preview`, display:

```
┌─────────────────────────────────────────────────┐
│ AMS Mapping Preview                             │
├─────────────────────────────────────────────────┤
│ ✓ Filament 0: PLA magenta → AMS slot 0          │
│ ✓ Filament 1: PETG grey → AMS slot 1            │
│ ⚠ Filament 2: (none loaded — will fail)         │
└─────────────────────────────────────────────────┘

[Confirm Upload]  [Cancel]
```

**Styling:**
- ✓ = exact match (green)
- ⚠ = type-only match (yellow)
- ✗ = unmapped (red)

**Behavior:**
- If any filament is unmapped (red), **Confirm Upload button is disabled**
- Tooltip on disabled button: *"Load all required materials in the AMS before uploading."*
- Operator can still click to see warnings, or cancel and add materials to AMS

### 10.2 Projects Detail — Gcode List

When viewing a Part's gcodes, show a small badge indicating mapping status:

```
benchy_x1c.3mf                           [Delete]
├─ AMS Mapping: 2/2 filaments matched    (green badge)
└─ Estimated: 4h 12m · 120g filament
```

On hover, show tooltip: *"PLA magenta (slot 0), PETG grey (slot 1)"*

### 10.3 Jobs Page — Current Job Preview

When hovering over a printing job or in the queue, show which AMS slots the job is using:

```
Job: benchy_x1c on X1C_01
├─ Status: Uploading…
├─ AMS slots: 0 (PLA magenta), 1 (PETG grey)
└─ ETA: 4h 12m
```

This reassures the operator that the correct materials are being used.

---

## 11. What NOT to Build in Phase 7

Explicitly out of scope. Do not implement any of the following:

- **Automatic material procurement / suggestion** — phase 8 candidate
- **Color palette management** beyond storing hex values — use the existing Filament Library (`filament_types` / `filament_colors` tables)
- **Manual slot override after mapping fails** — phase 8 candidate; phase 7 blocks dispatch with clear error
- **Multi-printer dispatch coordination** — if multiple X1C printers need the same print, each queries its own AMS independently
- **Firmware-level AMS reconfiguration** — do not reorder AMS slots programmatically
- **Non-Bambu printers** — phase 7 is Bambu-only; phase 8+ may extend to other multi-material systems (e.g., multi-extrusion on Prusa MK4, if supported)
- **Historical mapping tracking** — do not log which slots were used for past jobs (reserved for phase 8 analytics)

---

## 12. Phase 7 Acceptance Criteria

Phase 7 is complete when **all 7** of the following pass:

| # | Acceptance Criterion |
|---|---|
| 1 | A `.3mf` file with a correctly formatted filament declaration can be parsed to extract material type and color for each slot |
| 2 | Uploading a multi-color `.3mf` to a Bambu printer automatically generates AMS mapping rows matching declared filaments to loaded materials |
| 3 | The upload response includes an `ams_preview` showing each filament's match status (exact / type-only / unmapped) |
| 4 | An unmapped filament (no matching material loaded in AMS) blocks upload confirmation with a clear error message |
| 5 | When dispatching a job with AMS mappings, the scheduler resolves the mappings at dispatch time using the printer's current AMS state and builds the correct `ams_mapping` MQTT payload |
| 6 | A change to AMS configuration (e.g., swapping a filament tray to a different slot) does not break existing gcode records — dispatch re-resolves the mappings dynamically |
| 7 | The `/api/ams-mapping/preview` endpoint correctly shows what AMS slots would be used for a given gcode + printer combination, matching the dispatcher's intention |

---

## Phase 7 Notes & Rationale

### Why Not Store Slot Numbers?

Early drafts stored physical AMS slot numbers directly in the `gcodes` table. This approach breaks when:
- Operator reorders AMS trays
- Printer firmware updates or resets AMS calibration
- Farm has multiple X1C printers with different AMS configurations

**Storing matching criteria** (type + color) instead makes the system resilient. The dispatch logic is responsible for the final slot resolution, which happens in real time.

### Why Block Dispatch on Unmapped Filaments?

Phase 7 takes a conservative approach: if a filament declared in the `.3mf` cannot be found in the current AMS state, dispatch fails with a clear error. This prevents:
- Silent fallback to external spool (which may not be configured)
- Accidental single-color printing of a multi-color design
- Operator confusion ("why did the print only use one color?")

Phase 8+ could offer a "use external spool" override if the use case justifies it.

### Why a Separate Matching Algorithm?

The matching logic must run at two separate times:
1. **Upload time** — to show the operator a preview
2. **Dispatch time** — to resolve the final slot numbers

By extracting it into `material-matcher.js`, we avoid code duplication and ensure both paths use identical logic.

### Color Tolerance

Bambu Studio exports colors as 6-digit hex. Color libraries (e.g., Filament Library) may store colors differently or with slight variations. A small tolerance (5% per channel) accommodates:
- Hex rounding errors
- Display/perception differences between different devices
- Slight variations in filament dye batches

The tolerance is conservative enough to avoid false positives while being practical for real-world use.

---

## Appendix: Example Walkthrough

### Scenario: Multi-Color Print with Exact Match

**Setup:**
- Operator uploads `benchy_2color_x1c.3mf` (needs PLA magenta #FF00FF and PETG grey #808080)
- Printer X1C_01 has AMS configured: slot 0 = PLA #FF00FF, slot 1 = PETG #808080

**Upload Flow:**

1. File uploaded to `POST /api/gcodes/upload`
2. Server extracts filaments:
   ```
   [ 
     { index: 0, type: 'PLA', color: '#ff00ff' },
     { index: 1, type: 'PETG', color: '#808080' }
   ]
   ```
3. Server queries X1C_01's current AMS state (MQTT):
   ```
   [ 
     { slot: 0, type: 'PLA', color: '#ff00ff' },
     { slot: 1, type: 'PETG', color: '#808080' },
     { slot: -1, type: null, color: null }
   ]
   ```
4. Matching algorithm produces:
   ```
   [
     { declared_index: 0, match_type: 'exact', matched_slot: 0 },
     { declared_index: 1, match_type: 'exact', matched_slot: 1 }
   ]
   ```
5. Server stores two rows in `gcode_ams_mappings`:
   ```
   gcode_id=42, filament_slot_idx=0, match_type='exact', declared_material='PLA', declared_color='#ff00ff'
   gcode_id=42, filament_slot_idx=1, match_type='exact', declared_material='PETG', declared_color='#808080'
   ```
6. Response to client:
   ```json
   {
     "gcode": { "id": 42, ... },
     "ams_preview": [
       { "filament_slot": 0, "declared_type": "PLA", "declared_color": "#ff00ff", "note": "Exact match in AMS slot 0" },
       { "filament_slot": 1, "declared_type": "PETG", "declared_color": "#808080", "note": "Exact match in AMS slot 1" }
     ]
   }
   ```
7. UI shows green checkmarks; upload is confirmed

**Dispatch Flow (hours later):**

1. Job queued for X1C_01 with gcode_id=42
2. Scheduler calls `uploadAndPrint(printer, path, filename, { gcode_id: 42, ams_mappings: [...] })`
3. Bambu driver queries current AMS state (may have changed):
   ```
   [
     { slot: 0, type: 'PETG', color: '#808080' },    ← changed!
     { slot: 1, type: 'PLA', color: '#ff00ff' },      ← changed!
     { slot: -1, type: null, color: null }
   ]
   ```
4. Driver re-runs matching for each mapping:
   - Filament slot 0 (PLA magenta): now found in slot 1 → resolved to 1
   - Filament slot 1 (PETG grey): now found in slot 0 → resolved to 0
5. MQTT payload: `ams_mapping: [ 1, 0 ]` (filament 0 → slot 1, filament 1 → slot 0)
6. Print starts with correct materials despite operator reordering the AMS trays

---

End of Phase 7 Specification.
