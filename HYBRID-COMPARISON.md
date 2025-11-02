# HYBRID COMPARISON: nd-06.html vs stig.html

## THE PROBLEM: Why nd-06.html shows nothing

**Root Cause:** Chicken-and-egg initialization problem
- Words start with `opacity: 0` (hidden)
- Words only reveal when orb passes within 80px
- **No initial orb is spawned**
- User must click a word to spawn orb
- **But can't see words to click them!**

**Fix Required:** Spawn initial orb on page load

---

## GENETIC LINEAGE

### **nd-06.html (HYBRID-01)**
```
nd-02 (word-particle) × nd-01 (physics)
```

### **stig.html (Canvas Stigmergy)**
```
nd-02 (stigmergic orb) × nd-05 (canvas neural)
```

---

## FUNDAMENTAL ARCHITECTURE DIFFERENCE

| Aspect | nd-06.html | stig.html |
|--------|------------|-----------|
| **Rendering** | DOM nodes | Canvas 2D |
| **Granularity** | Word-level | Character-level |
| **Text Storage** | HTML elements | JavaScript objects |
| **Animation** | CSS transitions | Canvas draws |
| **Proximity** | Linear search O(N) | Spatial hash grid O(1) |
| **Memory** | ~1N DOM nodes | ~10N canvas particles |
| **Performance** | DOM layout thrashing | GPU-accelerated |

---

## DETAILED COMPARISON

### **1. TEXT PARSING**

#### **nd-06.html: Word-level (from nd-02)**
```javascript
const words = text.split(/\s+/);  // Split on whitespace
words.forEach((word, i) => {
    const span = document.createElement('span');
    span.className = 'word-particle';
    span.textContent = word;
    // ... create DOM element
});
```

**Granularity:** WORD  
**Nodes Created:** ~50-100 per paragraph  
**Advantage:** Readable, semantic units  
**Disadvantage:** Coarse-grained (can't animate individual letters)

---

#### **stig.html: Character-level (from nd-05)**
```javascript
corpus.forEach(text => {
    for (let i = 0; i < text.length; i++) {
        const char = text[i];
        if (char !== ' ') {
            state.characters.push(new CharacterParticle(
                char, x, y, fontSize
            ));
        }
    }
});
```

**Granularity:** CHARACTER  
**Nodes Created:** ~500-1000 per paragraph (10x more than words)  
**Advantage:** Fine-grained animation (letter-by-letter jitter)  
**Disadvantage:** More particles to manage

---

### **2. RENDERING SYSTEM**

#### **nd-06.html: DOM-based**
```javascript
word.element.style.left = word.x + 'px';
word.element.style.top = word.y + 'px';
word.element.classList.add('revealed');  // CSS handles opacity transition
```

**Mechanism:** Browser layout engine  
**GPU:** Limited (CSS transforms only)  
**Reflow:** Yes (every position update)  
**Max Particles:** ~500-1000 (before jank)

**Pathologies:**
- Layout thrashing (read `getBoundingClientRect()` then write `style`)
- Forced synchronous layouts
- Can't batch updates

---

#### **stig.html: Canvas-based**
```javascript
ctx.clearRect(0, 0, width, height);  // Clear canvas
state.characters.forEach(char => {
    char.render(ctx, showTrails);  // Draw each character
});
state.orbs.forEach(orb => {
    orb.render(ctx);  // Draw each orb
});
```

**Mechanism:** Canvas 2D API (GPU-accelerated)  
**GPU:** Full acceleration  
**Reflow:** None (canvas is single element)  
**Max Particles:** ~10,000+ (hardware-dependent)

**Advantages:**
- Single canvas element (no DOM bloat)
- Batch all draws in one frame
- No layout calculations
- Full control over rendering

---

### **3. PROXIMITY DETECTION**

#### **nd-06.html: Linear search O(N)**
```javascript
function revealNearby(centerX, centerY, radius) {
    state.words.forEach(word => {  // Check EVERY word
        const dist = Math.hypot(word.x - centerX, word.y - centerY);
        if (dist < radius) {
            word.revealed = true;
            word.element.classList.add('revealed');
        }
    });
}
```

**Complexity:** O(N) where N = word count  
**Cost:** ~100 distance calculations per orb per frame  
**Optimization:** Viewport culling (skip off-screen words)

---

#### **stig.html: Spatial hash grid O(1)**
```javascript
// Spatial partitioning (from stig.html lines 400-450)
const CELL_SIZE = 100;
const grid = new Map();

function getCellKey(x, y) {
    const cellX = Math.floor(x / CELL_SIZE);
    const cellY = Math.floor(y / CELL_SIZE);
    return `${cellX},${cellY}`;
}

function revealNearby(orb) {
    const cells = getNeighborCells(orb.x, orb.y);  // Only 9 cells
    cells.forEach(cell => {
        cell.characters.forEach(char => {  // Much smaller subset
            char.illuminate(orb.x, orb.y, 80);
        });
    });
}
```

**Complexity:** O(1) average (constant time)  
**Cost:** ~20-30 distance calculations per orb per frame (90% reduction!)  
**Optimization:** Only check characters in nearby grid cells

**How it works:**
1. Divide canvas into 100×100px grid cells
2. Assign each character to its cell
3. When orb at (x,y), only check 9 cells (3×3 around orb)
4. Massive speedup for large particle counts

---

### **4. PHYSICS SYSTEM**

#### **nd-06.html: Word repulsion (from nd-01)**
```javascript
// Repulsion between ALL words (O(N²))
for (let i = 0; i < words.length; i++) {
    for (let j = i + 1; j < words.length; j++) {
        const a = words[i], b = words[j];
        const dx = b.x - a.x;
        const dy = b.y - a.y;
        const dist = Math.hypot(dx, dy) || 1;
        
        if (dist < 200) {
            const force = 2000 / (dist * dist);
            const fx = (dx / dist) * force;
            const fy = (dy / dist) * force;
            
            a.vx -= fx; a.vy -= fy;
            b.vx += fx; b.vy += fy;
        }
    }
}
```

**Type:** Global repulsion + center attraction  
**Purpose:** Prevent word overlap, keep words on-screen  
**Cost:** O(N²) nested loop (100 words = 10,000 checks)  
**Optimization:** Only repel if within 200px

---

#### **stig.html: Character spring-back (from nd-05)**
```javascript
update() {
    // Damping
    this.vx *= 0.95;
    this.vy *= 0.95;
    this.x += this.vx;
    this.y += this.vy;
    
    // Spring back to original position
    const dx = this.originalX - this.x;
    const dy = this.originalY - this.y;
    this.vx += dx * 0.01;
    this.vy += dy * 0.01;
}
```

**Type:** Individual spring forces (no inter-particle)  
**Purpose:** Characters jitter when revealed, then settle  
**Cost:** O(N) linear (each character independent)  
**Advantage:** No N² scaling problem

---

### **5. STIGMERGIC TRAILS**

#### **nd-06.html: SVG paths (from nd-02)**
```javascript
function createTrail(source, target) {
    const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
    const cx = (source.x + target.x) / 2;
    const cy = (source.y + target.y) / 2 - 50;
    
    const d = `M ${source.x} ${source.y} Q ${cx} ${cy} ${target.x} ${target.y}`;
    path.setAttribute('d', d);
    path.setAttribute('class', 'trail-path');
    
    trailSvg.appendChild(path);
    
    // CSS fade over 8 seconds
    setTimeout(() => path.classList.add('fading'), 100);
    setTimeout(() => path.remove(), 8000);
}
```

**Type:** SVG Bezier curves  
**Persistence:** 8 seconds (CSS transition)  
**Rendering:** Browser SVG engine  
**Advantage:** Smooth anti-aliased curves  
**Disadvantage:** More DOM elements (memory)

---

#### **stig.html: Canvas trail array (from nd-05)**
```javascript
class Orb {
    constructor() {
        this.trail = [];
        this.maxTrailLength = 50;
    }
    
    update() {
        // Add current position to trail
        this.trail.push({ x: this.x, y: this.y, life: 1.0 });
        if (this.trail.length > this.maxTrailLength) {
            this.trail.shift();
        }
        
        // Decay trail life
        this.trail.forEach(point => {
            point.life -= 0.02;
        });
        this.trail = this.trail.filter(p => p.life > 0);
    }
    
    render(ctx) {
        this.trail.forEach(point => {
            const alpha = point.life * 0.4;
            const size = this.radius * 0.3 * point.life;
            ctx.fillStyle = `rgba(68, 255, 68, ${alpha})`;
            ctx.arc(point.x, point.y, size, 0, Math.PI * 2);
            ctx.fill();
        });
    }
}
```

**Type:** Array of position points  
**Persistence:** 50 frames (1-2 seconds at 30fps)  
**Rendering:** Canvas circles  
**Advantage:** No DOM (pure JS array)  
**Disadvantage:** Shorter persistence than nd-06

**Character Trail Memory:**
```javascript
class CharacterParticle {
    illuminate(orbX, orbY) {
        if (dist < threshold * 0.5) {
            this.trailIntensity = 1.0;  // Mark as "visited"
        }
    }
    
    update() {
        if (this.trailIntensity > 0) {
            this.trailIntensity -= 0.002;  // 8-second fade
        }
    }
    
    render(ctx, showTrails) {
        if (showTrails && this.trailIntensity > 0) {
            ctx.fillStyle = `rgba(255, 68, 68, ${this.trailIntensity * 0.3})`;
            ctx.arc(this.x, this.y, 20, 0, Math.PI * 2);
            ctx.fill();
        }
    }
}
```

**Type:** Per-character intensity value  
**Persistence:** 8 seconds (matches nd-02!)  
**Rendering:** Red halo around character  
**Innovation:** Combines orb trail + character "scent marking"

---

### **6. INITIALIZATION**

#### **nd-06.html: NO INITIAL ORB (broken!)**
```javascript
function init() {
    // Parse words, create DOM elements
    state.words.forEach(/* ... */);
    
    // Start loops
    requestAnimationFrame(physicsLoop);
    requestAnimationFrame(renderLoop);
    
    // ❌ NO ORB SPAWNED!
}
```

**Result:** All words hidden, no orb to reveal them, user sees blank screen

---

#### **stig.html: Spawns initial orb**
```javascript
// INIT
initCharacters();
state.orbs.push(new Orb(window.innerWidth / 2, window.innerHeight / 2));
animate();
```

**Result:** Orb immediately starts moving and revealing characters

---

## PERFORMANCE COMPARISON

| Metric | nd-06.html | stig.html | Winner |
|--------|------------|-----------|--------|
| **Rendering** | DOM layout | Canvas 2D | stig.html |
| **Proximity** | O(N) linear | O(1) grid | stig.html |
| **Physics** | O(N²) repulsion | O(N) spring | stig.html |
| **Memory** | 1N DOM + 1N objects | 10N objects | nd-06.html |
| **Setup** | Simple | Complex | nd-06.html |
| **Scalability** | ~500 words max | ~5000 chars max | stig.html |
| **Accessibility** | ✅ Selectable | ❌ Canvas blob | nd-06.html |

---

## WHEN TO USE EACH

### **Use nd-06.html when:**
- ✅ Need screen reader support (DOM = accessible)
- ✅ Want selectable/copyable text
- ✅ Small particle count (< 500 words)
- ✅ Semantic HTML matters
- ✅ SEO/indexing required

### **Use stig.html when:**
- ✅ Need high particle count (1000s of characters)
- ✅ Pure visual experience (not text document)
- ✅ Mobile performance critical
- ✅ Want fine-grained animation control
- ✅ Need spatial partitioning optimization

---

## PATHOLOGY SUMMARY

### **nd-06.html Issues:**

1. 🔴 **CRITICAL: No initial orb** (user sees nothing)
2. 🔴 **O(N²) physics** (100 words = 10,000 checks)
3. 🟡 **O(N) proximity** (no spatial partitioning)
4. 🟡 **DOM thrashing** (getBoundingClientRect per frame)
5. 🟢 **Fixed:** Memory leaks (orb pool)
6. 🟢 **Fixed:** Double parsing (memoized)

### **stig.html Advantages:**

1. ✅ **O(1) proximity** (spatial hash grid)
2. ✅ **O(N) physics** (independent spring forces)
3. ✅ **No DOM thrashing** (canvas-only)
4. ✅ **Character-level granularity** (fine animation)
5. ✅ **Dual stigmergy** (orb trails + character scent)

---

## BREEDING RECOMMENDATIONS

### **HYBRID-02 (Next Generation):**

**Cross:** nd-06.html × stig.html

**Keep from nd-06:**
- Word-level semantics (more readable than characters)
- SVG trails (smoother than canvas circles)
- Accessibility (DOM-based)

**Keep from stig:**
- Spatial hash grid (O(1) proximity)
- Canvas rendering for physics visualization
- Initial orb spawn (fix visibility bug)
- Character spring-back animation

**Novel mutation:**
- **Hybrid rendering:** DOM words + Canvas orbs/trails
- **Adaptive granularity:** Words for reading, characters for animation
- **Semantic clustering:** Words from same essay attract each other

---

## FIX FOR nd-06.html

```javascript
// Add to init() function, before requestAnimationFrame:

// Spawn initial orb in center
const centerWord = state.words[Math.floor(state.words.length / 2)];
if (centerWord) {
    setTimeout(() => {
        spawnOrb(centerWord);
    }, 500);  // Delay to let physics settle
}
```

This ensures:
1. User sees something immediately
2. Words start revealing from center outward
3. User can then click revealed words to spawn more orbs
