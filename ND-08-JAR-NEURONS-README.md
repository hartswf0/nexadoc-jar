# JAR-NEURONS (nd-08.html)

## 🧬 Genetic Formula

```
nd-08 = (nd-02 × nd-05) × Three.js
```

**Parents:**
- nd-02: Organic stigmergy, audio feedback, word particles
- nd-05: Neural firing, threshold effects
- Three.js: 3D rendering, spatial computation

**Generation:** F1 (new branch)  
**Birth Date:** 2025-11-02 00:25 UTC-04:00

---

## 🏺 The Jar Metaphor

Inspired by Wallace Stevens' "Anecdote of the Jar" and 3D text visualization:

> "I placed a jar in Tennessee,  
> And round it was, upon a hill."

The jar becomes a **neural container** where:
- Text wraps around the cylindrical surface in bands
- Neurons (words) fire when clicked
- Neural signals propagate around the jar's circumference
- The jar can be rotated to reveal different perspectives

---

## ✨ Core Features

### **1. 3D Cylinder Geometry**
- Transparent glass-like jar (opacity: 0.3)
- Wireframe outline (green #44ff44)
- CylinderGeometry(radius: 2, height: 4, segments: 32)
- Double-sided rendering

### **2. Text Bands**
- Words arranged in horizontal bands around cylinder
- Each word is a Three.js Sprite with canvas texture
- Text positioned at radius 2.05 (just outside jar surface)
- Color-coded by type:
  - Essays: Red (0xff4444)
  - Poems: Green (0x44ff44)
  - Prompts: Blue (0x4444ff)

### **3. Neural Firing**
- Click any word → fires that neuron
- Audio feedback: essay=440Hz, poem=523Hz, prompt=349Hz
- Visual: scale(1 → 1.3 → 1) over 300ms
- Opacity pulse: 0.8 → 1.0 → 0.8
- Propagates to neighbors in same band (50ms delay each)

### **4. Interaction Controls**
- **Drag to spin**: Rotate jar on Y-axis
- **Scroll to zoom**: Camera moves in/out (z: 3-10)
- **Click text**: Fire individual neurons
- **Auto-rotation**: Gentle 0.001 rad/frame when not dragging

### **5. Audio System** (inherited from nd-02)
- Web Audio API tones
- Type-specific frequencies
- Cascade tones on propagation (220Hz)
- Volume: 0.01-0.03

---

## 📊 Inherited Alleles

### From nd-02 (Organic Stigmergy):
- ✅ **Audio morse feedback** - Tone generation system
- ✅ **Word particles** - Text granularity
- ✅ **Type-based color** - Essays/Poems/Prompts distinction
- ⏳ **Stigmergic trails** - Not yet implemented in 3D

### From nd-05 (Neural):
- ✅ **Neural firing animation** - Scale + opacity pulse
- ✅ **Propagation** - Fire spreads to neighbors
- ⏳ **Threshold rings** - Could add as particle rings around jar
- ⏳ **Action potentials** - Could visualize as 3D pulses

### Novel in nd-08:
- 🧬 **3D cylindrical space** - Text in spatial jar
- 🧬 **Camera perspective** - Zoom/rotate viewing
- 🧬 **Raycasting interaction** - 3D click detection
- 🧬 **Canvas text sprites** - Dynamic text rendering
- 🧬 **Circumferential propagation** - Fire travels around jar

---

## 🎨 Visual Structure

```
Scene
├── Camera (PerspectiveCamera, FOV: 50°)
├── Jar (CylinderGeometry)
│   ├── Main mesh (transparent)
│   ├── Wireframe (green)
│   └── Text Sprites (children)
│       ├── Band 0 (Y: 1.5) - Essay words
│       ├── Band 1 (Y: 0.7) - Poem words
│       ├── Band 2 (Y: -0.1) - Poem words
│       └── Band 3 (Y: -0.9) - Prompt words
└── Lights
    ├── AmbientLight (0x404040)
    └── PointLight (0x44ff44) at (0,5,5)
```

---

## 💻 Technical Details

### **Text Sprite Creation:**
```javascript
1. Split text into words
2. For each word:
   - Calculate angle: i * (2π / wordCount)
   - Position: (r*cos(θ), y, r*sin(θ))
   - Create canvas (256×64)
   - Render text to canvas
   - Create texture from canvas
   - Create sprite with texture
   - Add to jar mesh
```

### **Neural Firing:**
```javascript
1. Raycaster detects clicked sprite
2. Play audio tone (type-specific frequency)
3. Animate sprite: scale×1.3, opacity→1.0
4. Find neighbors (same Y-band)
5. Propagate with 50ms delay cascade
6. Each neighbor: scale×1.2, 220Hz tone
```

### **Rotation:**
```javascript
- Mouse down → isDragging = true
- Mouse move → jar.rotation.y += deltaX * 0.01
- Auto-rotate: jar.rotation.y += 0.001 (when not dragging)
```

---

## 🔄 Comparison with Parents

| Feature | nd-02 | nd-05 | nd-08 |
|---------|-------|-------|-------|
| **Dimension** | 2D DOM | 2D Canvas | 3D WebGL |
| **Text layout** | Horizontal columns | Node graph | Cylindrical bands |
| **Interaction** | Click blobs | Click neurons | Click 3D text |
| **Rotation** | ✗ | ✗ | ✅ Drag to spin |
| **Depth** | ✗ | ✗ | ✅ Camera Z |
| **Audio** | ✅ | ✗ | ✅ |
| **Firing** | Orb travel | Canvas pulse | 3D scale |
| **Propagation** | Ribbon | Neighbors | Circumferential |

---

## 🚀 Future Enhancements

### **Phase 2:**
- [ ] Stigmergic trails as 3D curves (TubeGeometry)
- [ ] Particle system for neural sparks
- [ ] Multiple concentric jars (essays outer, poems middle, prompts inner)
- [ ] Depth-based interaction (scroll to change active band)
- [ ] Glow post-processing (UnrealBloomPass)

### **Phase 3:**
- [ ] Neurotransmitter variants in 3D (spiral paths)
- [ ] Physics forces (word repulsion on jar surface)
- [ ] Action potential visualization (traveling pulse)
- [ ] Save/Load jar states
- [ ] Export as 3D model (GLTF)

---

## 📐 Dimensions

- **Jar radius:** 2.0 units
- **Jar height:** 4.0 units
- **Text radius:** 2.05 units (slightly outside jar)
- **Camera distance:** 5.0 units (default), 3-10 (zoom range)
- **Sprite size:** 0.5 × 0.125 units
- **Band spacing:** 0.8 units vertical

---

## 🎯 Design Principles

1. **Spatial containment** - Text lives inside/on jar boundary
2. **Circumferential continuity** - Fire propagates around cylinder
3. **Perspective depth** - 3D reveals relationships 2D can't
4. **Tactile rotation** - Drag interaction feels physical
5. **Neural embodiment** - Words as neurons in a jar

---

## 🧬 Categorical Analysis

### **Entities (Objects):**
- E₁: Scene (3D world)
- E₂: Jar (CylinderGeometry)
- E₃: TextSprite[] (word particles in 3D)
- E₄: Camera (perspective viewer)
- E₅: Raycaster (3D click detector)

### **Morphisms (Transformations):**
- μ₁: Click → Raycast → FireNeuron
- μ₂: FireNeuron → AudioTone + ScaleAnimation
- μ₃: Propagate → NeighborCascade (50ms delay)
- μ₄: Drag → RotateJar (deltaX × 0.01)
- μ₅: Scroll → ZoomCamera (deltaY × 0.01)
- μ₆: Time → AutoRotate (0.001 rad/frame)

### **Olog (Ontology Log):**
```
nd-08 is JAR_NEURAL_ORGANISM

Contains:
├─ 3D cylinder (jar boundary)
├─ Text sprites (neural particles on surface)
├─ Click → Raycast → Fire morphism
├─ Rotation control (drag + auto)
├─ Audio feedback (inherited)
└─ Propagation (circumferential wave)

Novel properties:
├─ Spatial depth (Z-axis)
├─ Camera perspective
├─ 3D raycasting
└─ Cylindrical topology
```

---

## 🎭 The Jar as Metaphor

The jar is not just a container—it's a **cognitive space**:

- **Words** = Neurons in suspension
- **Bands** = Memory layers (stratified time)
- **Rotation** = Perspective shift
- **Firing** = Synaptic activation
- **Propagation** = Thought cascading around associative loops

> "The jar was round upon the ground  
> And tall and of a port in air."

In nd-08, the jar becomes a **neural petri dish** where language organisms fire and propagate in 3D space.

---

**Grade:** A (successfully adapts 2D neural structure to 3D jar topology)

**Status:** ✅ Core features working, ready for Phase 2 enhancements
