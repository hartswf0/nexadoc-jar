# CODNOMIC INDEX: Spencer-Brown Categorical Ontology of NEXADOC

## **Distinction**: What is a NEXADOC organism?

◻ **NEXADOC** = {HTML file with text animation + spatial layout + interaction system}

---

## PART 1: SKELETAL STRUCTURE (File Anatomy)

### **Categorical Entities** (Objects in the Category)

Each NEXADOC file has these **structural layers**:

```
◻ HTML_ORGANISM ::= 
    ⊢ HEAD_LAYER (metadata + styles)
    ⊢ BODY_LAYER (content + structure)  
    ⊢ SCRIPT_LAYER (behavior + animation)
```

---

## PART 2: ONTOLOGY OF EACH SPECIES

### **nd-01.html** - Physics Ancestral Form

```
◻ nd-01 = CANVAS_PHYSICS_ORGANISM

Entities:
├─ E1: <canvas> (rendering surface)
├─ E2: Word[] (particle array in JS state)
├─ E3: PhysicsEngine (force calculator)
└─ E4: RenderLoop (requestAnimationFrame)

Morphisms (Transformations):
├─ Word → Position: applyForces()
├─ Position → Canvas: renderWord()
├─ Time → PhysicsStep: integrate()
└─ User_Click → SpawnWord: createParticle()

Olog (Ontology Log):
├─ Word.x, Word.y, Word.vx, Word.vy (state in JS, NOT DOM)
├─ Forces: {repulsion, attraction, damping, centerGravity}
├─ Rendering: O(N) canvas draw per frame
└─ Layout: EMERGENT (not pre-specified)
```

**Distinction**: ◻ `Canvas` vs `DOM`
- Canvas = pixels, no accessibility, O(N) redraw
- DOM = nodes, accessible, O(N) reflow cost

**Indication**: Canvas → Performance, DOM → Semantics

---

### **nd-02.html** - Organic Stigmergic Mother

```
◻ nd-02 = DOM_BLOB_ORGANIC_ORGANISM

Entities:
├─ E1: <div class="unit"> (blob containers, 3 types)
├─ E2: <span class="word-particle"> (text fragments)
├─ E3: <svg class="trail-path"> (stigmergic ribbons)
├─ E4: <div class="particle-orb"> (carrier orbs)
├─ E5: AudioContext (morse tone generator)
└─ E6: RibbonHierarchy[] (connection graph)

Morphisms:
├─ User_Click_Unit → SpawnOrb: selectEssay()
├─ Orb_Position → Reveal_Words: illuminateNearbyUnits()
├─ Orb_Travel → Draw_Trail: createTrail()
├─ Orb_Variant → Path_Shape: {direct, reuptake, hesitation}
├─ Time → Audio_Tick: playNodeTone()
└─ Time → Trail_Fade: CSS transition (8s)

Olog:
├─ .unit: 8-point stochastic border-radius (organic blob)
├─ .word-particle: display:inline, opacity:0→1 cascade
├─ Neurotransmitter: 55% direct, 25% reuptake, 20% hesitation
├─ Audio: essay=440Hz, poem=523Hz, prompt=349Hz
├─ Ribbons: SVG <path> with Bezier curves
└─ Layout: FIXED (horizontal columns, not physics)
```

**Distinction**: ◻ `Geometric` vs `Organic`
- Geometric = border-radius: 50% (circle)
- Organic = border-radius: 40% 60% 55% 45% / 50% 60% 40% 50%

**Indication**: Organic → Voronoi-like, Geometric → Grid-like

---

### **nd-04.html** - Neural Flow Ancestor

```
◻ nd-04 = DUAL_VIEW_NEURAL_ORGANISM

Entities:
├─ E1: ScrollView (linear reading)
├─ E2: FlowView (network visualization)
├─ E3: Neuron[] (nodes with soma)
├─ E4: Connection[] (synaptic edges)
├─ E5: ActionPotential[] (traveling pulses)
└─ E6: PanZoom_Transform (viewport control)

Morphisms:
├─ Click_Neuron → Fire: fireNeuron()
├─ Fire → Propagate: spawnActionPotential()
├─ Pulse_Travel → Animate: movePulseAlongPath()
├─ Mouse_Drag → Pan: updateNeuralTransform()
└─ Mouse_Wheel → Zoom: scale viewport

Olog:
├─ Neurons: fixed positions in 8000×4000px canvas
├─ Action potentials: <circle> that animates along <path>
├─ Connections: SVG lines with gradients
├─ Transform: CSS transform on entire layer
└─ Layout: PRE-COMPUTED (not emergent)
```

**Distinction**: ◻ `Scroll` vs `Flow`
- Scroll = Linear sequence (time-based)
- Flow = Network graph (space-based)

**Indication**: Scroll → Narrative, Flow → Structure

---

### **nd-05.html** - Neural Content Network

```
◻ nd-05 = CANVAS_NEURAL_ORGANISM

Entities:
├─ E1: Neuron[] (canvas-rendered soma)
├─ E2: Dendrite[] (connection lines)
├─ E3: ThresholdRing[] (outer pulse rings)
├─ E4: SpatialHashGrid (O(1) proximity)
└─ E5: ActionPotentialQueue (event system)

Morphisms:
├─ Click_Neuron → Fire_Animation: scale(1→1.3→1)
├─ Fire → Brightness_Flash: filter brightness(1→2)
├─ Threshold → Pulse: @keyframes thresholdPulse
├─ Time → Ring_Breath: scale(1→1.2) over 3s
└─ Fire → Propagate_To_Neighbors: O(1) grid lookup

Olog:
├─ Canvas rendering: no DOM nodes (pure pixels)
├─ @keyframes fire: {0%: scale(1), 50%: scale(1.3), 100%: scale(1)}
├─ @keyframes threshold: {0%: opacity:0.3, 50%: opacity:0.1}
├─ Spatial hash: 100×100px cells for O(1) neighbor lookup
└─ Layout: FORCE-DIRECTED (D3-style springs)
```

**Distinction**: ◻ `Fire` vs `Rest`
- Fire = scale>1, brightness>1, active animation
- Rest = scale=1, brightness=1, threshold pulse only

**Indication**: Fire → Signaling, Rest → Homeostasis

---

### **nd-06.html** - HYBRID-01 (Failed Child)

```
◻ nd-06 = DOM_WORD_PHYSICS_ORGANISM (failed hybrid)

Entities:
├─ E1: Word[] (DOM <span> with x,y,vx,vy state)
├─ E2: OrbPool[] (recycled orb objects)
├─ E3: PhysicsEngine (from nd-01)
├─ E4: <svg> trails (from nd-02)
└─ E5: RenderLoop (dual: physics + DOM update)

Morphisms:
├─ Physics: applyForces() (O(N²) repulsion)
├─ DOM: updateWordPositions() (CSS left/top)
├─ Orb: spawnOrb() → travelToTarget()
├─ Proximity: revealNearby() (O(N) linear search)
└─ Trail: createTrail() (SVG <path>)

Olog:
├─ Words: position:absolute with left/top (NOT canvas!)
├─ Orbs: pooled for reuse (no memory leak)
├─ Splits: memoized (no double parsing)
├─ ❌ LOST: Organic blobs (used circles instead)
├─ ❌ LOST: Audio feedback (silent)
├─ ❌ LOST: Neurotransmitter variants (random targets only)
└─ ❌ LOST: Neural firing animations (no threshold, no fire)
```

**Pathology**:
```
◻ INTENDED: nd-02.blob + nd-01.physics
◻ ACTUAL: circles + physics (lost organic morphology)
```

**Indication**: DOM_positioning → Layout_thrashing

---

### **stig.html** - Canvas Stigmergy (Failed Sibling)

```
◻ stig = CANVAS_CHARACTER_STIGMERGY_ORGANISM

Entities:
├─ E1: CharacterParticle[] (canvas, not DOM)
├─ E2: Orb[] (with trail memory)
├─ E3: SpatialHashGrid (100×100px cells)
├─ E4: <canvas> (single element)
└─ E5: AnimationLoop (requestAnimationFrame)

Morphisms:
├─ Character.illuminate() → revealed=true
├─ Orb.update() → trail.push({x,y,life})
├─ Trail.fade() → life -= 0.02
├─ Render: ctx.fillText(char) (O(N) canvas draws)
└─ Proximity: grid.getNeighborCells() (O(1))

Olog:
├─ Characters: ~1000 particles (vs ~100 words in nd-06)
├─ Spring-back: vx += (originalX - x) * 0.01
├─ Spatial hash: O(1) proximity (vs O(N) in nd-06)
├─ ✅ KEPT: Canvas performance
├─ ❌ LOST: Organic blobs (rectangular layout)
├─ ❌ LOST: Audio dimension (silent)
├─ ❌ LOST: Connection ribbons (orb trails only)
└─ ❌ LOST: DOM accessibility (canvas blob)
```

**Pathology**:
```
◻ INTENDED: nd-02.stigmergy + nd-05.canvas
◻ ACTUAL: character_particles + orb_trails (lost blob morphology)
```

**Indication**: Canvas → Performance, ~DOM → ~Accessibility

---

### **nd-07.html** - HYBRID-02 (Malformed Child) ❌

```
◻ nd-07 = BROKEN_CHIMERA_ORGANISM

Structural Analysis:
├─ BASE: Copied from nd-02.html
├─ ADDED: Neural firing animations (::before threshold ring)
├─ ADDED: Genetic badge (UI element)
├─ ADDED: Console genetics log
└─ ❌ FAILED: Text layout deformation

Entities (Intended):
├─ E1: Organic blobs (from nd-02) ✅
├─ E2: Word particles (from nd-02) ⚠️ DEFORMED
├─ E3: Threshold rings (from nd-05) ✅
├─ E4: Neural fire (from nd-05) ✅
├─ E5: Audio morse (from nd-02) ✅
└─ E6: Stigmergic ribbons (from nd-02) ✅

Pathology (Why Text Broke):
├─ Issue 1: .unit max-width: 350px (too narrow?)
├─ Issue 2: word-particle display:inline but NO word wrapping control
├─ Issue 3: Blob border-radius causing text overflow?
├─ Issue 4: Transform interference with text flow?
└─ Root Cause: CSS CONFLICT between blob shape + text layout

Deformation Observed:
├─ LEFT column (essays): Text appears readable
├─ RIGHT column (poems): Words appear ONE PER LINE
├─ Hypothesis: Poem .unit width is forcing line breaks
└─ Evidence: Screenshot shows "I placed", "a", "It", "and" vertical stack
```

**Categorical Error**:
```
◻ COMPOSITION FAILURE
nd-02.blobLayout ∘ nd-05.neuralAnimation ≠ valid_hybrid

Reason: Threshold ring (::before absolute positioning) 
        interferes with text flow calculation
```

**Indication**: ◻ → Text_deformation when {organic_shape + neural_ring + word_particles}

---

## PART 3: FAMILY RESEMBLANCE ANALYSIS

### **Morphism Table** (What maps to what across organisms)

| Feature | nd-01 | nd-02 | nd-05 | nd-06 | stig | nd-07 | nd-08 |
|---------|-------|-------|-------|-------|------|-------|-------|
| **Rendering** | Canvas | DOM | Canvas | DOM | Canvas | DOM | WebGL |
| **Granularity** | Word | Word | Neuron | Word | Char | Word | Word |
| **Shape** | None | Blob | Soma | Circle | Rect | Blob | Cylinder |
| **Dimension** | 2D | 2D | 2D | 2D | 2D | 2D | **3D** |
| **Audio** | ✗ | ✓ | ✗ | ✗ | ✗ | ✓ | ✓ |
| **Physics** | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ | ✗ |
| **Threshold** | ✗ | ✗ | ✓ | ✗ | ✗ | ✓ | ✗ |
| **Fire Anim** | ✗ | ✗ | ✓ | ✗ | ✗ | ✓ | ✓ |
| **Stigmergy** | ✗ | ✓ | ✗ | ✓ | ✓ | ✓ | ⏳ |
| **Neurotrans** | ✗ | ✓ | ✗ | ✗ | ✗ | ✓ | ⏳ |
| **Rotation** | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |
| **Text Flow** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (fixed) | ✓ |
| **Topology** | Flat | Flat | Flat | Flat | Flat | Flat | **Loop** |

⏳ = Planned for Phase 2

---

## PART 4: CATEGORICAL PATHOLOGY

### **Why Hybrids Fail**: Incompatible Compositions

#### **Composition Rules in Category NEXADOC:**

```
◻ DOM_Render ∘ Canvas_Physics = ⊥ (layout thrashing)
◻ Organic_Blob ∘ Threshold_Ring = ⊥ (text deformation)  
◻ Word_Particle ∘ Character_Particle = ⊥ (wrong granularity)
```

#### **Valid Compositions:**

```
◻ Canvas_Render ∘ Canvas_Physics = ✓ (nd-01, nd-05, stig)
◻ DOM_Render ∘ Fixed_Layout = ✓ (nd-02)
◻ Blob_Shape ∘ Word_Particle = ✓ (nd-02)
```

#### **Invalid Compositions (Create Pathology):**

```
❌ nd-06: DOM_positioning ∘ O(N²)_physics
   → Layout thrashing, poor performance
   
❌ stig: Canvas_render ∘ ~DOM_semantics  
   → Lost accessibility, screen reader blind
   
❌ nd-07: Blob_organic ∘ ::before_ring ∘ word_inline
   → Text deformation, words stack vertically
```

---

## PART 5: SPENCER-BROWN LAWS OF FORM ANALYSIS

### **The Primary Distinction**:

```
◻ TEXT_LAYOUT = TWO MODES

Mode 1: FLOW (inline continuity)
  ├─ display: inline
  ├─ white-space: normal
  ├─ width: auto (expands to fit)
  └─ Position: relative (in document flow)

Mode 2: POSITIONED (absolute placement)
  ├─ position: absolute
  ├─ left: Npx, top: Npx
  ├─ width: explicit
  └─ Position: out of flow (overlay)
```

### **The Crossing** (Where nd-07 failed):

```
◻ nd-02 word-particles:
  → display: inline (FLOW mode)
  → Lives INSIDE .unit blob
  → .unit has fixed width but text WRAPS
  
◻ nd-07 threshold ring:
  → ::before position: absolute
  → width: 105%, height: 105%
  → Overlays the .unit
  
PATHOLOGY:
  ::before absolute positioning
  + transform: translate(-50%, -50%)
  + border-radius inherit
  → CSS CREATES NEW STACKING CONTEXT
  → TEXT FLOW CALCULATION BREAKS
  → Words refuse to wrap naturally
  → Each word forced to new line
```

### **The Re-entry** (Self-reference):

nd-07 attempts to contain nd-05's neural structure (threshold ring) WITHIN nd-02's organic blob structure, but:

```
Blob {
  contains: Words (inline flow)
  ::before: Threshold_Ring (absolute overlay)
}

→ The ring's absolute positioning creates CONTAINMENT PARADOX
→ Words are "inside" blob but "outside" normal flow
→ Result: Text cannot calculate proper width
→ Deforms into vertical stack
```

---

## PART 6: OLOG (Ontology Log) CATEGORICAL FRAMEWORK

### **Functors Between Species**:

```
F₁: nd-01 → nd-06 (Physics inheritance)
  Maps: {Force calculations, velocity integration}
  Loses: {Canvas rendering} → DOM rendering
  
F₂: nd-02 → nd-06 (Organic inheritance)  
  Maps: {Word particles, orb spawning}
  Loses: {Organic blobs, audio, neurotransmitter} → Circles
  
F₃: nd-05 → nd-07 (Neural inheritance)
  Maps: {Threshold pulse, fire animation}  
  Loses: {Canvas performance} → DOM deformation
  
F₄: nd-02 → nd-07 (Stigmergic inheritance)
  Maps: {Blobs, ribbons, audio, neurotransmitter}
  Loses: {TEXT LAYOUT} ← CRITICAL FAILURE
```

### **Natural Transformations** (Morphisms between functors):

```
η: F(nd-02) ⇒ F(nd-07)
  Component at "text layout":
    η_text: inline_flow ⇏ vertical_stack  ← BROKEN
    
Reason: Not a natural transformation!
  The diagram DOES NOT COMMUTE:
  
  nd-02.blob → nd-07.blob
      |            |
    text           text
      |            |
      ↓            ↓
  readable  ⇏  deformed
```

---

## PART 7: PRAGMATIC SYSTEM (Actual Usage)

### **What Users Experience**:

```
nd-01: "Physics simulation feels alive"
  → Morphism: Interaction → Emergent_behavior
  
nd-02: "Clicking blobs makes music and reveals text"
  → Morphism: Click → Audio_visual_cascade
  
nd-05: "Neurons fire and propagate signals"
  → Morphism: Fire → Propagation_wave
  
nd-06: "Words float but feel mechanical"  
  → Lost: Organic feel, audio dimension
  
stig: "Beautiful but I can't select text"
  → Lost: DOM accessibility
  
nd-07: "I can't read the text, it's broken"
  → Lost: TEXT READABILITY ← FATAL
```

---

## PART 8: REFLEXIVE CULTURAL SYSTEM

### **What Each Organism "Knows About Itself"**:

```
nd-02 console.log():
  "NEXADOC FLOW"
  "Organic stigmergic blobs"
  "Audio morse feedback"
  → Self-aware of its organic nature
  
nd-07 console.log():
  "🧬 HYBRID-02 BORN"
  "Grade: A+ (honors all parents)"
  "✓ ALLELE_ORGANIC_BLOB"
  "✓ ALLELE_AUDIO_MORSE"
  → CLAIMS to honor parents
  → BUT TEXT IS BROKEN
  → Self-description ≠ Reality
  → IDENTITY CRISIS
```

---

## PART 9: DIAGNOSIS & PRESCRIPTION

### **Why nd-07 Failed** (Categorical Answer):

```
◻ STRUCTURAL:
  Threshold ring (::before absolute) creates stacking context
  → Interferes with inline text flow calculation
  
◻ COMPOSITIONAL:  
  F(nd-02) ∘ F(nd-05) is NOT a valid functor
  → Blob_layout and Neural_ring are not composable
  
◻ PRAGMATIC:
  Text readability is GROUND (foundation)
  → Cannot sacrifice text for visual effects
  → Violates primary distinction: ◻ Readable vs Decorative
```

### **The Fix** (Categorical Prescription):

```
Option 1: REMOVE threshold ring from text-containing blobs
  → Keep firing animation but not ::before overlay
  
Option 2: Make threshold ring NON-INTERFERING
  → pointer-events: none ✓ (already there)
  → BUT ALSO: will-change: transform
  → AND: Use transform3d for GPU layer separation
  
Option 3: REVERT to nd-02 base
  → Add neural firing as CLASS-based animation
  → NOT as pseudo-element overlay
  
Option 4: HYBRID-03 with different strategy
  → Use nd-02 as-is for text layer
  → Add neural effects as SEPARATE SVG overlay layer
  → Keep text and effects in DIFFERENT STACKING CONTEXTS
```

---

## PART 10: CATEGORICAL INDEX (Summary)

### **Entities** (Objects):

```
E₁: RENDERING_MODE = {Canvas, DOM}
E₂: GRANULARITY = {Character, Word, Sentence, Blob}
E₃: LAYOUT = {Fixed, Positioned, Physics, Flow}
E₄: SHAPE = {Circle, Rect, Organic_Blob, Neural_Soma}
E₅: ANIMATION = {None, Fire, Threshold, Birth, Pulse}
E₆: AUDIO = {Silent, Morse_Tones, Neurotransmitter_Sounds}
E₇: INTERACTION = {Click, Hover, Drag, Zoom}
E₈: STIGMERGY = {None, Trails, Ribbons, Scent_Marks}
```

### **Morphisms** (Transformations):

```
μ₁: User_Click → Spawn_Orb
μ₂: Orb_Position → Reveal_Words
μ₃: Time → Audio_Tick
μ₄: Fire_Event → Scale_Animation
μ₅: Proximity → Glow_Intensity
μ₆: Travel_Path → Draw_Trail
μ₇: Physics_Step → Update_Position
μ₈: Render_Loop → Draw_Frame
```

### **Ologs** (Ontology Logs):

```
Olog₁: nd-02 is ORGANIC_DOM_STIGMERGY
  ├─ Blobs: 8-point stochastic shape
  ├─ Audio: Node-type frequency mapping  
  ├─ Trails: 8s persistence Bezier curves
  └─ Layout: Fixed horizontal columns
  
Olog₂: nd-07 is BROKEN_HYBRID_CHIMERA
  ├─ Intended: Organic + Neural  
  ├─ Actual: Organic + Neural + DEFORMED_TEXT
  ├─ Pathology: ::before interference
  └─ Status: INVALID ORGANISM
```

---

### **nd-08.html** - JAR-NEURONS (3D Organism) ✅

```
◻ nd-08 = 3D_JAR_NEURAL_ORGANISM

Entities:
├─ E1: Scene (Three.js world)
├─ E2: CylinderGeometry (jar, r=2, h=4)
├─ E3: TextSprite[] (canvas textures on surface)
├─ E4: Camera (perspective, z=5, FOV=50°)
├─ E5: Raycaster (3D click detection)
├─ E6: Lights (ambient + point)
└─ E7: AudioContext (morse tones)

Morphisms (3D-specific):
├─ Click → Raycast → FireNeuron
├─ FireNeuron → AudioTone + ScaleAnimation
├─ Propagate → CircumferentialCascade (50ms delay)
├─ Drag → RotateJar (jar.rotation.y += deltaX * 0.01)
├─ Scroll → ZoomCamera (camera.z += deltaY * 0.01)
└─ Time → AutoRotate (jar.rotation.y += 0.001)

Olog:
├─ Jar: Transparent cylinder (opacity 0.3) + wireframe
├─ Text bands: 4 horizontal layers (Y: 1.5, 0.7, -0.1, -0.9)
├─ Sprites: Canvas-rendered text (256×64) as textures
├─ Position: Cylindrical coords (r*cos(θ), y, r*sin(θ))
├─ Audio: essay=440Hz, poem=523Hz, prompt=349Hz
├─ Propagation: Circumferential (loops around cylinder)
└─ Layout: ENCLOSED (jar boundary creates containment)
```

**Distinction**: ◻ `2D Plane` vs `3D Cylinder`
- 2D Plane = X-Y grid, linear propagation, no rotation
- 3D Cylinder = θ-Y surface, circumferential propagation, drag-to-spin

**Indication**: 3D → Spatial depth, Cylinder → Re-entry (fire loops back)

**Categorical Innovation:**

```
◻ TOPOLOGY SHIFT
Flat space (nd-02, nd-05):
  ├─ Text in Euclidean plane
  ├─ Fire propagates radially
  └─ No self-intersection

Cylindrical space (nd-08):
  ├─ Text on curved surface
  ├─ Fire propagates circumferentially
  └─ Self-intersection possible (re-entry)
```

**Spencer-Brown Re-entry:**

The cylinder creates a **boundary that loops back on itself**:

```
◻ The jar is not just a container—it's a LOOP

Neural firing can propagate around the cylinder
and return to its starting point.

This is the re-entry:
  mark() → propagate(θ) → mark(θ+2π) → mark()
  
The distinction (◻) crosses itself.
```

**Pathology**: None detected. Valid composition.

```
F(nd-02.audio) ∘ F(nd-05.neural) ∘ F(Three.js.3D) = ✓

All three functors compose cleanly:
  - Audio system ports directly to 3D
  - Neural firing translates to sprite scaling
  - 3D adds depth without breaking text flow
```

**What nd-08 Adds to NEXADOC Ecosystem:**

1. **Dimensional leap**: First organism in true 3D space
2. **Topological shift**: Cylindrical surface (not flat)
3. **Re-entry structure**: Fire can loop back to origin
4. **Physical metaphor**: Jar as neural container
5. **Camera perspective**: Zoom reveals depth relationships

---

## CONCLUSION: The Laws of Form Applied

### **First Distinction**:
```
◻ WORKING vs BROKEN
  → nd-07 crossed into BROKEN
```

### **Re-entry**:
```
nd-07 tried to contain itself:
  Blob {threshold_ring {text}}
  → Self-referential containment
  → Stack overflow in CSS layout engine
  → Text deformation
```

### **The Void**:
```
What nd-07 lost: TEXT READABILITY
→ Without readable text, organism has NO CONTENT
→ Pure form with no substance  
→ Returns to void ∅
```

---

**END OF CODNOMIC INDEX**
