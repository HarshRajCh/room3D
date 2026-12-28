# AI-Ready Room Master Specification (v6.1)

> HOW TO USE: Paste this whole document into any AI chat, then fill in Section 10 (TASK).
> Treat it as the single source of truth. Do not invent or change dimensions. If something is ambiguous or conflicts, list it under "QUESTIONS" BEFORE assuming. Section 8 holds confirmed decisions and open items.
> WHEN THE ROOM CHANGES: edit the relevant section here, add a line to Section 8, bump the version, and ask the AI to restate what changed.

## Changes since v6
- Floor: the 13 cm gap around the SE pillar is measured from the pillar's SKIRTING face (owner's wording), not the bare pillar face. Pillar notch corrected: west edge X 292 → 290.5, north edge Y 26.5 → 28.
- HTML v6.1 adds two 2D tabs: "Floor Mosaic" (structure only, with gap dimensions and a corner detail) and "Ceiling Plan" (reflected ceiling plan).
- New Section 3.1 lists the ceiling items.

## 1. Global geometry, coordinates, colours
- Units: centimetres. Display units in the HTML app: cm | m+cm | inches | ft+in (1 in = 2.54 cm).
- Room (inner, wall-face to wall-face): East–West 333 (330 floor-clear + 1.5 skirting at each end), North–South 270, height 310.
- Walls: W1 = West (270×310), W2 = South (333×310, bright yellow), W3 = East (270×310, "AC wall"), W4 = North (333×310).
- CAD coordinates (use these everywhere): origin = floor, SW corner (W1/W2 inner faces). +X = East (X=0 W1, X=333 W3). +Y = North (Y=0 W2, Y=270 W4). +Z = Up (0 floor, 310 ceiling).
- Elevation views are "inside view" (facing the wall from inside): W1 left = South, right = North. W2 left = East, right = West. W3 left = North, right = South. W4 left = West, right = East.
- Plan views (floor and ceiling) use the same orientation: North up, West left, East right, South down. The ceiling plan is a reflected plan (looking up) drawn with the same orientation as the floor plan.
- Measuring references used in this spec: W1 offsets from the South end; W2 offsets from the East end; W3 distances "d" from the North end (Y = 270 − d); W4 distances from the West end (X = d).
- Conversions: Sweet Home 3D plan (x right, y DOWN/south) → x = X, y = 270 − Y, elevation = Z. The HTML/Three.js model → x = 166.5 − X, z = Y, y = Z.
- Colours: W1, W3, W4, ceiling white #FFFFFF. W2 bright yellow #FDE047. W4 door, chowkhat, 3-door window and its chowkhat: sky blue RGB(135,206,235) #87CEEB. AC power cable: black #000000. Floor and skirting: white-cement mosaic, white. The HTML draws skirting grey #94A3B8 as a display aid only.
- Skirting: 16 high × 1.5 deep, white-cement mosaic. W1 full length; W2 except the pillar; W3 between the two pillars; W4 under the window; inside the cemented almirah it sits 16 high above the 5.4 base. The SE pillar also carries skirting, 1.5 deep, on its exposed faces.

## 2. Structural elements
- North chajja (continuous slab): X 0→333, Y 219→270 (51 deep), Z 205→213 (8 thick). Clear height above: 97 (82 under the lintel on W3/W4).
- SE pillar: X 305→333, Y 0→13.5, full height (28 along W2 × 13.5 projection). Pillar skirting faces: west face X 303.5, north face Y 15.
- NE pillar: X 320.5→333, Y 257.5→270, full height (12.5 × 12.5). It merges into the almirah's 14-cm right wall below the chajja.
- Lintels: W2 16 high (Z 294→310) × 13 deep (Y 0→13). W3 15 high (Z 295→310) × 13 deep (X 320→333). W4 15 high (Z 295→310) × 13 deep (Y 257→270). W1 has no lintel.

## 3. Ceiling (viewed from below)
### 3.1 Ceiling items
- Ceiling height 310, white.
- Lintels: W2 16H × 13D, W3 15H × 13D, W4 15H × 13D. W1 none.
- Chajja underside at Z 205 over the north strip (Y 219→270, full width), 51 deep. Loft above it: 82 clear under the lintel.
- Pillars: SE (X 305→333, Y 0→13.5) and NE (X 320.5→333, Y 257.5→270), both full height.
- Ceiling fan: Windle Pro Ultra High Speed, white, 1200 mm, 3 blades, at the absolute centre X 166.5, Y 135 (rod ≈26, motor ≈27 below the ceiling).
  * Fan tip (60 from the centre) to W1: 166.5 − 60 = 106.5.
  * Fan tip to AC face: 311 − (166.5 + 60) = 84.5.
- 1.5-ton AC: X 311→333 (22 deep), Y 65.5→147, Z 264→291.
- Tube light: X ≈329→333 (4 deep), Y 65.5→174, Z 240→243.
- Bulb on W1: Y centre 101.5, Z 249→258 (centre 253.5).
- The HTML Ceiling Plan tab draws these items with the fan clearances.

## 4. Floor: white-cement mosaic (owner-confirmed)
The floor and the skirting are one white-cement mosaic. The pattern is shown ONLY by 0.5 cm glass strips. There is no colour change anywhere.
- Plain mosaic gap: 13 cm, measured from
  * the SKIRTING FACE (X 1.5 and X 331.5; Y 1.5 and Y 268.5),
  * the SE PILLAR SKIRTING FACE (west face X 303.5, north face Y 15; this is the owner's "pillar skirting face"),
  * the cemented-almirah ELEVATION faces (west face X 194.5, front face Y 220).
- Border: 5.5 cm wide, with a 0.5 cm glass strip on its OUTER edge and on its INNER edge.
- Diamond field: 35 cm diamonds, separated from the border by 0.5 cm glass and from each other by 0.5 cm glass. The lattice starts at the field's SW corner (20.5, 20.5), which is a diamond tip. Diamonds are cut off at the field outline.
- DIAMOND SIZE: 35 is treated as the TIP-TO-TIP span, horizontal and vertical. If it is the side of the square, the tip-to-tip span is about 49.5. Confirm with the owner.
- Rings (CAD X, Y), clockwise from the SW corner:
  * Border outer edge (glass): (14.5,14.5) (290.5,14.5) (290.5,28) (318.5,28) (318.5,207) (181.5,207) (181.5,255.5) (14.5,255.5).
  * Border inner edge (glass): (20,20) (285,20) (285,33.5) (313,33.5) (313,201.5) (176,201.5) (176,250) (20,250).
  * Diamond field outline: (20.5,20.5) (284.5,20.5) (284.5,34) (312.5,34) (312.5,201) (175.5,201) (175.5,249.5) (20.5,249.5).
- Plain gaps: W1 X 1.5→14.5. W2 Y 1.5→14.5. W3 X 318.5→331.5. W4 Y 255.5→268.5. Pillar west X 290.5→303.5. Pillar north Y 15→28. Almirah west X 181.5→194.5. Almirah front Y 207→220.
- Cemented almirah base: X 210.5→319, Y 223→270, top Z 5.4. Plain mosaic, NO diamonds, no glass pattern.
- The mosaic ignores wooden furniture (almirah, table, bed, chair). It is set only by the skirting, the pillars and the cemented almirah.
- HTML constants: FLOOR = { gap: 13, band: 5.5, glass: 0.5, diamond: 35 }. The function floorRing(s, d) builds each ring with d = 0 (outer), 5.5 (inner) and 6 (field).

## 5. Walls (inside view)
### 5.1 W1 West (270 × 310)
Horizontal check 13.5+78.5+19+73+86 = 270. Vertical check 15.5+59.5+219+16 = 310.
1. Window 1: fixed translucent frosted glass, iron "+" frame. Offset 13.5 (Y 13.5→92), 78.5 W × 59.5 H, bottom 235 (Z 235→294.5).
2. Bulb: centre 101.5 from South; 52 below ceiling, 249 above floor; 9 diameter (centre Z 253.5).
3. Window 2: same type; gap 19; Y 111→184; 73 W × 59.5 H; bottom 235; 86 from the North end.
4. Chajja profile at the North edge: 51 wide, bottom 205, 8 thick.
5. Board A (primary): 22 W × 27 H, 130 from South (118 from North), bottom 143.
   Row 1 (7, left→right): Blank · Tube-light 2-way (paired with Board B) · Bulb · Ceiling fan · Fan regulator (1 module) · Fuse · Indicator LED (1 module).
   Row 2 (5): 6A 3-pin socket ×3 · Master switch for the three 6A sockets · Blank.
6. Board C: 2 × 16A sockets, 19.5 W × 12 H, 135 from South (115.5 from North), bottom 40.

### 5.2 W2 South (333 × 310, yellow)
Horizontal check 28+110+22+173 = 333. Vertical check 16+171+9+98+16 = 310.
1. Lintel 16 H × 13 D.
2. SE pillar at the East end (28 × 13.5 D).
3. Board B: 22 W × 9 H, 110 from the pillar (138 from the East end, 173 from the West end), bottom 114. Modules left→right: 2-way tube switch (paired with Board A) · master switch for both 6A sockets · 6A socket · 6A socket.

### 5.3 W3 East (270 × 310, white; "AC wall"; d from North end)
Vertical check 15+4+27+21+3+240 = 310. Clear span 270−51−13.5 = 205.5 (chajja→tube 45, chajja→AC 72).
1. Lintel 15 H × 13 D. NE pillar 12.5 × 12.5. SE pillar 13.5 along W3 × 28 projection.
2. Tube light: 108.5 W × 3 H, bottom 240, 52 from SE pillar. d 96→204.5 ⇒ Y 65.5→174; X ≈ 329→333. Controlled by 2-way switches on Boards A and B.
3. 1.5-ton split AC indoor unit: 81.5 W × 27 H × ≈22 D, Z 264→291 (21 above tube, 4 below lintel), 52 from SE pillar. d 123→204.5 ⇒ Y 65.5→147; X 311→333.
4. Board D (AC & auxiliary power): 9 W (out from wall) × 22 H × 6 D (along wall), Z 58→80. Bolted on the front (South-facing) end of the 14-cm right masonry wall of the cemented almirah, FLUSH with W3 (0 gap). Occupies d 50→56 ⇒ Y 214→220, X 324→333. Modules top→bottom: Switch 6A · MCB 16A (AC) · Socket 6A · Socket 16A (AC).
5. AC POWER CABLE (black): Himlite 2.5 sq mm × 4-core round cable, 1100 V. Surface-run on W3 about 0.9 cm off the wall (radius ≈0.7) as ONE L with exactly one corner and no zig-zag:
   - Start: AC North face (Y 147), Z 270.75 (= 264 + 25% of 27).
   - Segment 1: straight horizontal toward North to Y 217 (Board D centre line), 70 cm.
   - Corner at (Y 217, Z 270.75).
   - Segment 2: straight vertical down to Board D top, Z 80, 190.75 cm.

### 5.4 W4 North (333 × 310, white; X from West)
Vertical check 15+82+8+205 = 310. Horizontal check 103+91.5+16+108.5+14 = 333.
1. Lintel 15 H × 13 D.
2. Ventilator: 43.5 W × 25.5 H, X 24→67.5, Z 269.5→295. NO border; sealed/covered flush because of the AC.
3. Door + chowkhat #87CEEB: X 0→103 (flush with W1), 103 W × 205 H, 4-cm frame (leaf 95 × 201).
4. 3-door window #87CEEB: X 103→194.5 (91.5 W), Z 90→205 (115 H); 4-cm chowkhat + 4-cm partition; 1 single leaf (left) + 2 double leaves (right). Below it: 16 skirting + 74 plain wall.
5. Cemented almirah: X 194.5→333, floor to chajja (Z 0→205), outer depth 50 (Y 220→270), inner depth 47. Left wall 16 (X 194.5→210.5); right wall 14 (X 319→333); clear width 108.5.
   Z stack: base 5.4 (0→5.4) · bottom compartment 54 (5.4→59.4) · slab 1 8.5 (59.4→67.9) · middle zone 97 (67.9→164.9) · slab 3 9 (164.9→173.9) · top compartment 31.1 (173.9→205).
   Middle zone: left section 61.5 wide = lower 27.5 (67.9→95.4) + slab 2 7.5 (95.4→102.9) + upper 62 (102.9→164.9); vertical partition 10 wide × 97; right section 37 wide, full 97 open.
   Base: plain mosaic, no diamonds (see Section 4).

## 6. Furniture (toggleable; it never affects the floor mosaic)
1. WOODEN ALMIRAH: 90 W × 42.5 D × 179 H including 12-cm legs. Against W4, 1 cm off the wall: body Y 226.5→269. About 26 below the chajja.
   - POSITION (owner-confirmed): centred in the 91.5 gap between the door frame (X 103) and the cemented almirah (X 194.5). Centre X 148.75. Body X 103.75→193.75 (0.75 clear each side). It touches the cemented-almirah wall for practical purposes, and its doors open freely.
   - Doors: 2 front doors, 145.5 H, bottom 9 above the legs (Z 21→166.5). Left 40 W, right 38 W, ≈2 cm centre gap. Hinges 5.5 from door top and bottom. Brass handles.
   - CROWN: full length on 3 sides (front, left, right), NO crown at the back. Height 2.5 (Z 176.5→179), border 5.
     * Front border: 95.5 long, 5 wide, Y 221.5→226.5, fully in FRONT of the body face.
     * Left and right borders: 5 wide, each runs the FULL 42.5 depth (Y 226.5→269), flush with the back of the body. X 101→106 and 191.5→196.5. Each projects 2.75 beyond the body side ("shows half"); 2.25 rests on the body top.
     * Hollow (inside): 85.5 (X 106→191.5) × 42.5 (Y 226.5→269), open at the back. Check: 90 − 2×2.25 = 85.5.
     * Crown outer: 95.5 × 47.5. It overhangs the door-frame side and the cemented-almirah side by about 2 cm each. The owner accepts this. Do not "fix" it.
2. COMPUTER TABLE: 93 L (along W3) × 62.5 D × 80.5 H; sliding keyboard tray at Z 72.5 (8 below the top). The TOP is wider than the base, so the top sits flush against W3 (X 270.5→333) and the base is inset about 2 cm (so the skirting causes no gap). Y 126→219 (1 cm south of the cemented-almirah front). Centre Y 172.5. Board D (Y 214→220) sits at the table's north end; the owner accepts this.
3. SINGLE BED (box storage): 183 L × 97.5 W × 51 H = legs 18 + storage box 33; thin mattress, pillow at the East end. PULLED TO THE AC WALL (W3), not the yellow wall. Long axis East–West; the short end touches W3's skirting. X 148.5→331.5, Y 14.5→112, just north of the SE pillar (1 cm clear). Gap to W2: 14.5. Gap to the table: 126 − 112 = 14. Owner confirmed.
4. OFFICE CHAIR: adjustable height (gas lift), 5-star base with 5 castor wheels (radius 29), fixed backrest inclined backward (≈0.48 rad ≈ 27.5°). Overall height 122; seat top 58; overall width/depth 86 (seat front to backrest tip; seat 50×50); armrests Z ≈65–74. Faces the table (East): seat front X 261, seat centre X 236, backrest tip X ≈175, centre Y 172.5 (centred on the table).

## 7. Derived values (for validation)
wall width 333 · chajja top 213 · tube Y 65.5→174 · AC Y 65.5→147, Z 264→291 · AC to lintel 4 · cable 70 + 190.75 · W4 window 91.5 × 115 · almirah clear width 108.5 · right shelf 37 · crown outer 95.5 × 47.5 · crown hollow 85.5 × 42.5 · crown side overhang 2.75 · wooden almirah centre 148.75 · table X 270.5→333, Y 126→219 · bed gap to W2 14.5 · bed gap to table 14 · fan tip to AC face 84.5 · fan tip to W1 106.5 · border outer ring X 14.5→318.5, Y 14.5→255.5 · pillar notch X 290.5, Y 28 · diamond field starts (20.5, 20.5).

## 8. Decision log
Confirmed by the owner:
- Ventilator has no border and is covered by the AC.
- Board D module order: Switch 6A, MCB 16A, Socket 6A, Socket 16A.
- AC cable is a single L.
- Crown is full length on 3 sides, missing only at the back. Side borders run the full 42.5 depth. Hollow is 85.5 × 42.5.
- Wooden almirah is centred in the door-to-cemented-almirah gap. Its doors open freely.
- Table top is flush with W3 because the top is wider than the base.
- Bed is pulled to the AC wall with its gap on the yellow-wall side.
- Chair, unit picklist, and the measurements panel closed on load are as specified.
- Floor: white-cement mosaic, floor and skirting. 13 cm plain gap from the skirting faces, the SE pillar SKIRTING faces and the cemented-almirah elevation faces. 5.5 cm border with 0.5 cm glass on BOTH edges. 35 cm diamonds, 0.5 cm glass, lattice starting at the corner. No colour change. Almirah base plain mosaic. Furniture is not a reference for the floor.
Open items (ask the owner before building):
- Q1. Is 35 cm the diamond's tip-to-tip span (assumed) or its side length?
- Q2. HTML items not yet verified in a browser: the almirah label overlap in the plan; the 3D floor texture orientation (it should show the notches at the NE and SE); label crowding near the cemented almirah on the Floor Mosaic tab.
Everything else: none. If something conflicts, list it under QUESTIONS and do not change any dimension silently.

## 9. Current deliverable (for context)
Single-file index.html v6.1 (vanilla JS + SVG for 2D, Three.js r147 for 3D).
- Collapsible Measurements sidebar (closed on load), toggles (2D, 3D, Furniture, Inner Dims), unit picklist (cm / m+cm / in / ft+in).
- 2D tabs: Unfolded (all 4), W1, W2, W3, W4, Floor Plan (with furniture and the mosaic), Floor Mosaic (structure only, 13 cm gap dimensions, a highlighted 35 cm diamond, the lattice-start marker and a 60 × 60 cm SW corner detail), Ceiling Plan (reflected plan, lintels, chajja underside, pillars, fan with clearances, AC, tube, bulb).
- 3D orbit with auto-cutaway and a mosaic floor texture, electrical module cards, legend.
- Parameters live in DEFAULTS, FURN and FLOOR. The helpers almirahCenterX(), tableAlmGap(), bedLayout(), floorRing(), floorDiamonds() hold the derived layout.

## 10. TASK
[DESCRIBE YOUR TASK HERE] Examples:
- "Regenerate as a single-file HTML (2D + 3D)."
- "Build a Sweet Home 3D .sh3d (zip containing Home.xml). Say what you can actually produce, and apply the Section 1 conversions. Model the mosaic as a floor texture or room polygons."
- "Write a Blender (bpy) or SketchUp (Ruby) script."
- "Propose 3 remodeling layouts keeping all structure and electrical points fixed."
- "Export a Word/PDF drawing with a table per wall plus a floor-pattern sheet and a ceiling plan."