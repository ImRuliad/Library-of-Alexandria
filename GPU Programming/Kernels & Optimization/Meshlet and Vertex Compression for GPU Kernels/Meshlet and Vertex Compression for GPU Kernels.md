---
tags:
  - gpu-programming
  - kernels
  - compression
  - meshes
  - data-layout
  - simulation
aliases:
  - Meshlet Compression
  - Vertex Compression
  - Vertex Quantization
  - Dense Geometry Format
  - DGF
  - Crack-Free Quantization
  - Compressed Meshlets
status: complete
sources:
  - https://gpuopen.com/download/DGF.pdf
  - https://docs.vulkan.org/spec/latest/chapters/VK_AMDX_dense_geometry_format/dense_geometry_format.html
  - https://gpuopen.com/learn/animating-geometry-with-amd-dgf/
  - https://gpuopen.com/learn/introducing-amd-dgf-supercompression
  - https://gpuopen.com/dgf
  - https://gpuopen.com/learn/amd-dgf-an-open-geometry-compression-standard/
  - https://diglib.eg.org/handle/10.2312/egs20251050
  - https://arxiv.org/pdf/2404.06359
  - https://www.sciencedirect.com/science/article/abs/pii/S0097849325001335
  - https://gpuopen.com/learn/mesh_shaders/mesh_shaders-meshlet_compression/
  - https://coburggraphicslab.github.io/files/Meyer12DPD.pdf
  - https://diglib.eg.org/bitstream/handle/10.1111/cgf15002/v43i1_12_cgf15002.pdf
  - https://github.com/zeux/meshoptimizer
  - https://github.com/zeux/meshoptimizer/releases
  - https://zeux.io/2026/09/30/billions-of-triangles-redux/
  - https://devblogs.microsoft.com/directx/clas-ptlas-preview/
  - https://arxiv.org/html/2604.21749v2
  - https://www.ece.ucdavis.edu/~ahdhn/files/RXMesh_SIGGRAPH2021.pdf
  - https://yuanming.taichi.graphics/publication/2021-quantaichi/quantaichi.pdf
  - https://arxiv.org/pdf/2207.04658
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Meshlets|Meshlets]]
    - [[#Anchors and Offsets|Anchors and Offsets]]
    - [[#One Grid for the Whole Mesh|One Grid for the Whole Mesh]]
    - [[#Strips - One New Corner per Triangle|Strips: One New Corner per Triangle]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Inside a DGF Block|Inside a DGF Block]]
    - [[#Decoding a Corner in CUDA|Decoding a Corner in CUDA]]
    - [[#Decoding Any Triangle Without a Loop|Decoding Any Triangle Without a Loop]]
    - [[#A Small Test - Sizes|A Small Test: Sizes]]
    - [[#Does Decoding Pay|Does Decoding Pay]]
    - [[#When the Mesh Moves|When the Mesh Moves]]
    - [[#What Not to Compress|What Not to Compress]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A plain triangle mesh costs about 18 bytes per triangle. Cut into small blocks and packed tightly, it costs 3 to 8. This note is about how that works, what a CUDA kernel pays to read it, and what happens when the mesh moves.*

- **Store corners as small offsets.** A block of nearby triangles shares one starting point, the **anchor**. Each corner then needs 5 to 16 bits per axis, not 32.
- **Round the whole mesh to one grid.** If each block rounds on its own, blocks disagree about shared corners and gaps open. In this note's test, over 99.8% of shared corners split that way. With one common grid, none did.
- **Triangles need about 4 to 6 bits, not 96.** Walking along neighbors adds only one new corner per triangle, and most of those are simply "the next one".
- **Any triangle can be found without a loop.** A few bit counts replace the walk. The CUDA code below gave the right answer for all 7 million triangles it was checked on.
- **Decoding is not free.** Traced in software, AMD's format took 1.9 and 2.4 times as long as plain triangles. It pays when memory traffic is the limit, or when the mesh would not fit.
- **Moving meshes outgrow their bits.** After a 30-degree turn, every tightly packed block of a cloth overflowed. Giving all three axes the width of the block's diagonal fixed that for 19% more memory.
- **Do not compress a solver's own positions this way.** Rounding to 15 micrometers can be enough to switch off gravity.

## ***The Problem***
---
*Triangle meshes repeat themselves: neighbors share corners, and nearby corners share most of their digits. The usual layout stores all of that in full.*

An **indexed mesh** has two arrays: corner positions (three 32-bit floats, 12 bytes) and triangles (three 32-bit corner numbers, 12 bytes). A closed mesh has about half as many corners as triangles, so:

$$12 + 12 \cdot \tfrac{1}{2} = 18 \text{ bytes per triangle}$$

In plain words: two thirds of the memory goes to saying which corners belong together.

**Reading it is also scattered.** One triangle needs its three numbers, then three corners from three places. The GPU fetches memory in sectors of 32 bytes ([[Memory Coalescing]]). In the test below, one random triangle touched 4.2 sectors, or about 135 bytes, to use 48.

There are three reasons to want fewer bytes:

- **The mesh does not fit.** The Zorah scene takes 38.8 GB as released ([CuRast](https://arxiv.org/html/2604.21749v2)).
- **Bandwidth is the limit.** Fewer bytes per triangle means more triangles per second, if decoding is cheap enough ([[Roofline Model and Arithmetic Intensity]]).
- **The hardware wants it.** New ray tracing interfaces accept compressed corners directly.

[[Leaf Packing and Triangle Pairs in GPU BVHs]] covers how many triangles a tree leaf should hold. This note covers how a block stores them.

## ***Foundations***
---
*Three ideas do nearly all the work: small blocks, a common grid, and strips.*

### Meshlets

A **meshlet** is a small connected piece of a mesh with its own short list of corners. Typical limits are 64 to 256 corners and up to 256 triangles.

Inside it, a corner number fits in one byte. So a triangle takes 3 bytes instead of 12. The price is **duplication**: a corner on the border is stored in every meshlet that uses it.

**Worked example.** This note cut a bumpy sphere into meshlets of up to 64 corners and 124 triangles. They held 86 triangles on average, and corners were stored 1.49 times:

| Layout | Bytes per triangle |
|---|---|
| Indexed mesh, floats | 18.0 |
| Meshlets, byte indices, floats | 12.1 |
| Meshlets, byte indices, 16 bits per axis | 7.6 |

Both meshlet rows include a 16-byte header each.

**The idea is not only for graphics.** RXMesh cuts meshes into patches of about 512 to 768 triangles, so that a thread block can load one patch into shared memory and use 16-bit numbers there ([slides](https://www.ece.ucdavis.edu/~ahdhn/files/RXMesh_SIGGRAPH2021.pdf)).

### Anchors and Offsets

First round every coordinate to a grid with spacing $\delta$. The position is now a whole number $q$ times $\delta$. Then, for each block and axis, store the smallest value once and only the difference for each corner:

$$x = (A_x + o_x) \cdot \delta \qquad b_x = \lceil \log_2(\text{range}_x + 1) \rceil$$

In plain words: $A_x$ is the anchor, $o_x$ the offset, and $b_x$ the number of bits the offset needs. Small blocks have small ranges, so they need few bits.

**Worked example.** A block 3 cm wide on a grid of $2^{-13}$ m (0.12 mm) covers 246 steps. That fits in 8 bits. The anchor can use 24 bits, because it is stored once.

**Use a power of two for $\delta$.** Then the multiplication only changes the exponent of the float, so it adds no rounding of its own. In DGF the anchor has 24 bits and the offset up to 16. Their sum still converts to a 32-bit float exactly ([paper](https://gpuopen.com/download/DGF.pdf)).

### One Grid for the Whole Mesh

It is tempting to give every block its own spacing, fitted to its own box. Then two blocks round the same corner differently:

| Mesh | Shared corners | Split with one grid per block | Widest gap | Split with one common grid |
|---|---|---|---|---|
| Bumpy sphere | 104,713 | 100.0% | 155 µm | 0 |
| Cloth sheet | 85,384 | 99.9% | 164 µm | 0 |
| Thin ribbons | 21,154 | 100.0% | 131 µm | 0 |

(This note's CPU test, with a spacing of at most 122 µm.)

**A gap is worse in a simulation than on a screen.** A picture shows a missing pixel. In a collision kernel, a ray or a corner can slip through a mesh that was closed.

Published formats avoid this, mostly by sharing the spacing:

- DGF: "A single quantization factor is chosen for all triangles, thus preventing cracks" ([paper](https://gpuopen.com/download/DGF.pdf)).
- Kuth and others find the largest meshlet on each axis, give it 16 bits, and use that spacing everywhere. One test mesh then gets about 17.6 bits of precision over its full width, though each corner stores 16 ([paper](https://arxiv.org/pdf/2404.06359)).
- Laced Wires takes another way: it stores each corner exactly once, so there is nothing to disagree about ([paper](https://diglib.eg.org/bitstream/handle/10.1111/cgf15002/v43i1_12_cgf15002.pdf)).

**The largest block sets the spacing for all.** One huge triangle in the ground plane makes the whole mesh coarser. DGF's authors saw visible errors from the backdrops of San Miguel at 16 bits. Using 24 bits fixed it for 18% more memory.

**Different levels of detail must share it too,** or gaps appear where a fine block meets a coarse one ([meshoptimizer](https://github.com/zeux/meshoptimizer)).

### Strips - One New Corner per Triangle

Order the triangles so that each one shares an edge with the one before. Then each triangle needs only one new corner, and one flag that says which edge it continues from. This is a **generalized triangle strip**.

Now number the corners in the order in which they first appear. Most new corners are then just "the next number", which takes one bit to say. Only a corner that was seen before has to be named.

```mermaid
flowchart LR
    T0["Triangle 0<br/>corners 0, 1, 2<br/>nothing stored"] --> T1["Triangle 1<br/>edge 1 + next corner (3)<br/>3 bits"]
    T1 --> T2["Triangle 2<br/>edge 2 + next corner (4)<br/>3 bits"]
    T2 --> T3["Triangle 3<br/>edge 2 + corner 0 again<br/>3 bits + its number"]
```

## ***How We Got Here***
---
*The bit tricks are older than mesh shaders, and the first fast version was written in CUDA.*

- **2012, scans in CUDA.** Meyer and others unpack whole meshes with prefix sums. Median size is 4.6 bits per triangle, at up to 1.72 billion triangles per second on a GeForce GTX 580. There is no access to a single triangle: you unpack everything ([paper](https://coburggraphicslab.github.io/files/Meyer12DPD.pdf)).
- **2021, patches for computing.** RXMesh uses small patches and short indices for mesh processing.
- **2021, quantized solvers.** QuanTaichi packs simulation state into custom bit widths ([paper](https://yuanming.taichi.graphics/publication/2021-quantaichi/quantaichi.pdf)).
- **2024, unpacking per meshlet.** Kuth and others replace the scans by bit counts inside one meshlet, at about 5.9 bits per triangle ([paper](https://arxiv.org/pdf/2404.06359)). A longer journal version followed in 2025 ([abstract](https://www.sciencedirect.com/science/article/abs/pii/S0097849325001335)).
- **2024, fixed blocks.** AMD publishes DGF: 128 bytes, up to 64 triangles and 64 corners.
- **2025, direct access.** A short paper shows how to reach any triangle of a DGF block in constant time ([abstract](https://diglib.eg.org/handle/10.2312/egs20251050)). AMD also shows how to animate DGF blocks.
- **2026, a second layer.** DGF SuperCompression makes blocks smaller for storage. DirectX previews a compressed corner format for clusters.

## ***How It Works***
---
*First the layout of a real format, then the two decoding steps in CUDA, then measured sizes, cost, and motion.*

### Inside a DGF Block

Every block is 128 bytes ([specification](https://docs.vulkan.org/spec/latest/chapters/VK_AMDX_dense_geometry_format/dense_geometry_format.html)):

| Part | Size | Holds |
|---|---|---|
| Header | 20 bytes | Three 24-bit anchors, an 8-bit exponent for $\delta$, three bit widths, counts, first triangle id |
| User data | 0 or 4 bytes | Anything you like |
| Corner offsets, plus optional palettes | up to 96 bytes | 1 to 16 bits per axis |
| Repeated corner numbers | up to 24 bytes | 3 to 6 bits each |
| "First time" flags | 1 bit per corner slot | Is this corner new? |
| Strip codes | 2 bits per triangle | How this triangle continues |

The flags and codes are written backward from the end of the block. The first triangle's are left out, because they are always the same.

**The four strip codes:**

| Code | Name | Meaning |
|---|---|---|
| 0 | RESTART | Three corners of its own |
| 1 | EDGE1 | Continue from the previous triangle's second edge |
| 2 | EDGE2 | Continue from its third edge |
| 3 | BACKTRACK | Go back one more triangle and take its other edge |

BACKTRACK lets the strip visit a dead end, an **ear**, and carry on. It is what sets DGF apart from plain strips.

**All corners of a block have the same width,** and the three widths must add up to a multiple of four. So corner $v$ starts at a known bit, and you can read it without reading the others.

### Decoding a Corner in CUDA

```cpp
struct Head { int ax, ay, az; int bx, by, bz; float scale; int first; };

__device__ u32 bits(const u32* w, int p, int n) {        // n is 1..16
  return __funnelshift_r(w[p >> 5], w[(p >> 5) + 1], p & 31) & ((1u << n) - 1);
}
__device__ float3 corner(const u32* w, const Head& h, int v) {
  int p = h.first + v * (h.bx + h.by + h.bz);
  int x = h.ax + bits(w, p, h.bx);
  int y = h.ay + bits(w, p + h.bx, h.by);
  int z = h.az + bits(w, p + h.bx + h.by, h.bz);
  return make_float3(x * h.scale, y * h.scale, z * h.scale);
}
```

- **`Head`** holds the unpacked header. `first` is the bit where the offsets begin (160 in a DGF block without user data).
- **`bits`** reads `n` bits starting at bit `p`. The value may straddle two words, so it joins both, shifts right, and cuts off the rest. `__funnelshift_r` does the join and shift in one step.
- **`corner`** finds the start by multiplication, adds the anchor as a whole number, and scales last. Adding before scaling matters: both blocks then compute the same whole number for a shared corner, and so the same float.
- **Watch the end of the array.** `bits` always reads the next word too. In a DGF block the strip codes come after the offsets, so there is one.

Compiled for an A100-class target, this came to about 50 PTX instructions plus the loads. The test build wrote the funnel shift out as ordinary shifts, and PTX is not what finally runs, so take that as a rough size.

### Decoding Any Triangle Without a Loop

The strip says "continue from the previous triangle", which sounds like a walk from the start. Kuth and others noticed that a **bit search** can replace the walk for plain strips. For DGF, with its ears, the 2025 paper promises the same. Its full text could not be opened, so what follows is this note's own derivation and may differ from theirs.

Keep the codes as one 64-bit mask per kind. Bit $i$ belongs to triangle $i$. Three observations are enough:

1. **Where is my new corner?** Each triangle has one slot, and each RESTART adds two more. So triangle $i$'s last corner is at place $i + 2 \cdot (\text{restarts up to } i)$. That is a bit count.
2. **Which number does it have?** Count the "first time" flags before that place. If the slot is new, that count is the number. If not, the slots that were not new say where to look in the list of repeats.
3. **Where do the other two come from?** One is the newest corner of the triangle I continue from. The other has been kept since the strip last changed direction. Finding that spot is a search for the highest set bit.

Ears drop out first: the triangle just before a BACKTRACK is a dead end, so it is taken off the path. The BACKTRACK itself then counts as an ordinary step to the other side.

```cpp
__device__ u64 below(int n) { return n >= 64 ? ~0ull : (1ull << n) - 1; }
__device__ int  top(u64 m)  { return 63 - __clzll(m); }   // highest set bit

struct Topo { u64 restart, e1, e2, back, isNew[3]; const unsigned char* reuse; };

__device__ int third(const Topo& t, int i) {              // place of triangle i's last corner
  return i + 2 * __popcll(t.restart & below(i + 1));
}
__device__ int index(const Topo& t, int p) {              // corner number at place p
  int k = p >> 6, n = __popcll(t.isNew[k] & below(p & 63));
  for (int j = 0; j < k; ++j) n += __popcll(t.isNew[j]);
  return (t.isNew[k] >> (p & 63) & 1) ? n : t.reuse[p - n];
}
__device__ int3 triangle(const Topo& t, int i) {
  int p = third(t, i), c = index(t, p);
  if (t.restart >> i & 1) return make_int3(index(t, p - 2), index(t, p - 1), c);
  u64 path = ~(t.back >> 1);                              // leave out ears
  u64 e1 = t.e1 | (t.back & (t.e2 << 1));
  u64 e2 = t.e2 | (t.back & (t.e1 << 1));
  bool one = e1 >> i & 1;
  int par = top(path & below(i));
  int j   = top(path & ~(one ? e1 : e2) & below(i));      // where the turn last changed
  int fresh = index(t, third(t, par));
  int kept  = (t.restart >> j & 1) ? index(t, third(t, j) - (one ? 1 : 2))
                                   : index(t, third(t, top(path & below(j))));
  return one ? make_int3(fresh, kept, c) : make_int3(kept, fresh, c);
}
```

- **`Topo`** holds the masks. Bit 0 of `restart` must be set, and the first three bits of `isNew` too. A block has at most 192 corner slots, hence three words.
- **`third` and `index`** are observations 1 and 2.
- **`path`** clears the bit of every ear.
- **`e1` and `e2`** put each BACKTRACK on the side opposite to its ear.
- **`par`** is the triangle this one continues from. Its last corner is `fresh`.
- **`j`** is the nearest earlier triangle that turned the other way. Up to there, the second corner has not changed. `kept` reads it.
- **The two orders** in the last line keep the winding, so normals point the right way.

**What was checked.** The same functions, compiled for the CPU, were run on 483,840 triangles from three test meshes and on 6.5 million triangles in random legal strips. Every result matched the encoder. The code also compiles to PTX with Clang, using small stand-ins for the CUDA headers. It has not been run on a GPU.

**DGF packs its codes in pairs of bits.** To use the masks above, separate the pairs first. In a format of your own, store two bit planes instead and skip that step.

### A Small Test - Sizes

This note wrote an encoder with DGF's limits and rules: 128 bytes, 64 triangles, 64 corners, the same four codes. It fills blocks greedily, by adding the triangle that shares the most corners. The sphere has 327,680 triangles, the cloth (2 m wide) and the ribbons 320,000 each.

| Grid spacing | Sphere | Cloth | Ribbons | Triangles per block, cloth |
|---|---|---|---|---|
| 1 mm ($2^{-10}$ m) | 3.2 | 2.5 | 3.4 | 52 |
| 0.12 mm ($2^{-13}$ m) | 4.5 | 3.5 | 4.8 | 37 |
| 15 µm ($2^{-16}$ m) | 5.8 | 4.7 | 6.4 | 27 |
| 1 µm ($2^{-20}$ m) | 8.3 | 6.6 | 15.7 | 19 |
| Indexed floats | 18.0 | 18.0 | 24.3 | |

*Bytes per triangle.*

- **Triangles are nearly free.** Codes, flags and repeats took 2.7 to 4.8 bits per triangle. Everything else is corners.
- **Precision costs less than you may expect.** Eight times finer means three more bits per axis. That adds about 1 to 1.6 bytes per triangle.
- **Duplication grows as blocks shrink.** On the sphere, corners were stored 1.7 times at 1 mm and 2.05 times at 1 µm.
- **The last ribbon entry is a warning.** Long thin triangles span more than 16 bits on one axis at 1 µm. Blocks then stay 40% empty.

DGF's own results for scanned and game models are similar: 2.9 to 4.4 bytes at 14 bits, 3.1 to 5.4 at 16 bits, 3.7 to 7.0 at 24 bits ([Table 1](https://gpuopen.com/download/DGF.pdf)). There, the bits count across the whole model, not per block.

### Does Decoding Pay

**Count what one corner saves.** Take an H100: about 67 TFLOP/s in FP32 and 3.35 TB/s of memory bandwidth. A fused multiply-add counts as two operations, so that is about 33.5 trillion instructions per second, or 10 for every byte it can read.

A corner packed in 4 bytes instead of 12 saves 8 bytes. That buys the time of about 80 instructions. Decoding took about 50.

In plain words: even if every read comes from main memory, decoding a corner uses up more than half of what it saves. The estimate also treats integer work as if it were as fast as FP32, which flatters it. If the mesh already sits in the L2 cache, decoding is a pure loss.

So compare with measurements:

| Case | Result |
|---|---|
| CuRast, a CUDA rasterizer, Venice scene, 16-bit positions and packed indices | 1.06 to 1.38 times faster than uncompressed ([Table 2](https://arxiv.org/html/2604.21749v2)) |
| DGF blocks traced in a software shader | 1.9 and 2.4 times slower ([Table 5](https://gpuopen.com/download/DGF.pdf)) |
| Kuth and others, meshlets in a mesh shader | About twice as fast as the ordinary vertex pipeline, but slower than uncompressed meshlets in most scenes ([paper](https://arxiv.org/pdf/2404.06359), [article](https://gpuopen.com/learn/mesh_shaders/mesh_shaders-meshlet_compression/)) |

**The difference is how much you decode per read.**

- **CuRast streams.** Its first stage goes through all triangles in order, with fields that are simple to unpack: 16 bits per axis, one width for all indices of a mesh.
- **A ray tracer jumps.** It lands in a block, decodes one or a few triangles, and leaves. DGF's authors blame "the ALU cost of scanning the triangle strip". Their test walked the strip. The constant-time method came later.

**So unpack once and use often.** Give each block to a [[Warp Divergence and Warp-Level Primitives|warp]] or thread block, decode all corners into [[Shared Memory and Bank Conflicts|shared memory]], and then run the real work on plain floats:

1. Load the 32 words of the block. With 32 threads reading one word each, that is one perfectly coalesced 128-byte read.
2. Each thread decodes one corner into shared memory. 64 corners take 768 bytes.
3. After a barrier, each thread takes one triangle, finds its three numbers, and computes.

Each corner is now decoded once per block, not once per triangle. With the block's average of 20 to 50 triangles, part of the lanes stay idle.

**For single random triangles, blocks still read less.** A random triangle touched 2.9 to 3.4 sectors in a block, and 3.9 to 4.3 as an indexed mesh. That is a small gain for a lot of arithmetic.

### When the Mesh Moves

The triangles of a cloth stay the same while it moves. Only positions change. So keep the strip codes and rewrite the offsets every step.

**The trouble is the width.** A flat piece of cloth needs almost no bits for its height. Turn it upright, and height becomes its longest axis:

| Width rule (15 µm grid) | Bytes per triangle | Overflow after waves only | After 5° | After 30° | After 90° and 10% stretch |
|---|---|---|---|---|---|
| Exactly what the rest shape needs | 4.7 | 82% | 92% | 100% | 100% |
| One extra bit per axis | 5.1 | 54% | 67% | 99% | 100% |
| Two extra bits per axis | 5.6 | 18% | 22% | 93% | 99% |
| Diagonal of the block plus 10%, on all axes | 5.6 | 0% | 0% | 0% | 0% |
| Always 16 bits | 7.6 | 0% | 0% | 0% | 0% |

*Share of blocks in which at least one axis no longer fits. The waves are 2 cm high, 5 cm in the last column.*

- **Extra bits are the wrong fix.** They widen every axis a little. A rotation needs one axis to become as wide as another.
- **The diagonal is the right one.** However a block turns, no axis can exceed its diagonal. The added 10% covers stretching. It costs the same as two extra bits.
- **It does not cover everything.** A block that stretches beyond the margin still overflows. So check, and have an answer ready.

AMD's sample follows the same reasoning. It locks one width for all blocks (16, 12 or 8 bits, or 11/11/10), and picks the spacing "based on the diagonal length of the cluster AABB" with a padding factor ([article](https://gpuopen.com/learn/animating-geometry-with-amd-dgf/)). Its three models then took 13.4 to 15.0 bytes per triangle at 16 bits and 6.4 to 7.0 at 8 bits.

**One update step** in that sample, for each block:

1. Look up the moved corners. A table gives the original number of each stored copy.
2. Round them to the grid.
3. Take the smallest value per axis as the new anchor, with a warp-wide minimum.
4. Subtract, pack, and write the new offsets.

It updates 252,572 triangles in about 20 microseconds on a Radeon RX 7900 XT, animation included. The tree build after it took 770.

**Packed writes need atomics.** Two corners can share a 32-bit word, so the sample clears and sets bits with atomic AND and OR. In CUDA there are two ways around that: assemble the block in shared memory and store it whole, or use 16 bits per axis, where each value is an ordinary `ushort`.

**When a block does overflow:**

- **Detect it.** Compare the range with the width during step 3 and raise a flag. Without the check the high bits are cut off and the corner jumps. AMD warns of "severe artifacts", and its article names no check at run time.
- **Try new widths.** In the test after 30 degrees, 39% of the tight blocks would still have fit in 128 bytes with other widths. With one extra bit it was 83%.
- **Split the rest,** or keep a small list of blocks in plain floats.

### What Not to Compress

**A solver's own positions.** Many cloth and particle solvers compute velocity from the change in position: $v = (x_{new} - x_{old}) / \Delta t$. Rounding then acts on the motion itself.

**Worked example.** Grid of 15.3 µm, 600 steps per second:

- The smallest velocity that is not zero is $15.3\ \mu m \cdot 600 = 9.2$ mm/s.
- In the first step from rest, gravity moves a point by $9.81 / 600^2 = 27.3$ µm. That is 1.8 grid steps, so it rounds to 2. The object starts 12% too heavy.
- At 1,200 steps per second it is 6.8 µm, or 0.45 grid steps. It rounds to zero, and the object never starts to fall.

Work on quantized solvers takes more care:

- **More bits.** QuanTaichi uses 21 bits per axis for particle positions and stores velocity separately, with 17 fraction bits. Rounding to nearest was essential: rounding always one way made the material shear or swell ([paper](https://yuanming.taichi.graphics/publication/2021-quantaichi/quantaichi.pdf)).
- **Random rounding.** Without added noise, the kinetic energy of a test body came out 6.4 times too high. With it, the error was under 1%, for about 4% more time ([paper](https://arxiv.org/pdf/2207.04658)). See [[Stochastic Rounding on GPUs]].
- **Small speed gains.** QuanTaichi's particle test ran only 1.03 to 1.14 times faster than full precision. Memory was the real win.

**What works well** is a compressed copy for reading: static scenery, the previous step's shape, or a snapshot for the broad phase. Then widen your safety margin. Each corner moves by at most half a step per axis, so the distance between two surfaces changes by at most

$$\sqrt{3} \cdot \delta$$

In plain words: on the 15.3 µm grid, 26 µm. Add that to the contact margin and no contact is lost to rounding. For the exact tests, go back to the original floats.

### Choosing

| Your case | Use |
|---|---|
| Kernel reads every triangle once, mesh barely fits | 16-bit positions, one index width per mesh |
| Kernel works block by block | Meshlets with byte indices and 16-bit offsets |
| Memory is the only concern, static mesh | DGF-style blocks |
| Moving mesh, few bytes wanted | Blocks with diagonal widths, and an overflow check |
| Moving mesh, simple code wanted | 16 bits per axis, no atomics |
| Solver state | Plain floats |
| Files and streaming | meshoptimizer's codec or DGF SuperCompression |

**Start with the second row.** It takes the mesh from 18 to about 7.6 bytes per triangle with a few lines of code and no bit masks. Full DGF packing saves another 2 to 4.

## ***Where It Is Now***
---
*As of December 2026, the formats are public and the interfaces are starting to accept them. Hardware that reads DGF blocks directly has not shipped, as far as this note could find.*

**DGF.**

- The SDK is at version 1.2 (May 2026), with source for CPU and GPU decoding ([page](https://gpuopen.com/dgf)). The page says the format "will be directly supported by future GPU architectures".
- There is a provisional Vulkan extension by AMD. AMD and Samsung are working on one for several vendors ([post, May 2026](https://gpuopen.com/learn/amd-dgf-an-open-geometry-compression-standard/)).
- **SuperCompression** removes corners that several blocks of a cluster repeat, and stores differences. It shrinks DGF data by 17% to 31%, or 19% to 22% when both are also run through GDeflate. The original blocks can be rebuilt exactly. One CPU core rebuilt 7.2 million triangles as blocks in 0.15 seconds. AMD says a GPU decoder "is viable" but gives no timing ([post](https://gpuopen.com/learn/introducing-amd-dgf-supercompression)).

**DirectX.** The cluster preview of October 28, 2026 includes a corner format called `COMPRESSED1`: one anchor per cluster, a power-of-two scale, and packed offsets ([Microsoft](https://devblogs.microsoft.com/directx/clas-ptlas-preview/)). According to meshoptimizer's documentation, offsets can have up to 16 bits, and anchors 24. That is the same scheme as above. See [[Cluster Acceleration Structures for Dynamic Geometry]].

**meshoptimizer.** All in 2026 ([releases](https://github.com/zeux/meshoptimizer/releases), [guide](https://github.com/zeux/meshoptimizer)):

- Version 1.1 (April) added a codec for meshlet triangles, at about 5 to 7 bits each. It decodes at 7 to 10 GB/s on a CPU core. An example shader reaches over 150 GB/s on an RTX 5070.
- Versions 1.2 (June) and 1.3 (September) added a function that finds the common spacing for all clusters.
- On a scene with billions of triangles, the codec cut the triangle data from 9.8 GB to 2.6 GB ([post, September 2026](https://zeux.io/2026/09/30/billions-of-triangles-redux/)).

**CUDA.** CuRast (April 2026) is the clearest example found. Its compressed form of Zorah takes 21.7 GB instead of 38.8 GB, which is what lets it fit on a 24 GB card. Both of its codes are simple on purpose. No CUDA library with a ready-made meshlet decoder turned up in this search. General codecs for whole buffers are in [[GPU Data Compression]].

## ***Trade-offs & Open Problems***
---
*Compression moves the work from memory to arithmetic. Whether that is a good trade depends on how often each decoded value is used.*

| Layout | Bytes per triangle | Read one triangle | Update positions | Catch |
|---|---|---|---|---|
| Indexed floats | 18 | Simple, scattered | Simple | Size |
| Meshlets, floats | 12 | Simple | Write each copy | Repeated corners |
| Meshlets, 16-bit | 7.6 | A few instructions | Easy, no atomics | Common grid needed |
| DGF-style, tight | 3 to 8 | Bit counts and shifts | Overflows | Decode cost |
| DGF-style, diagonal widths | 5.6 (cloth, 15 µm) | The same | Atomics or whole-block writes | Overflow check |
| Storage codecs | 3 to 4 (AMD's five models) | Not possible | Not possible | Unpack first |

- **Few GPU timings outside graphics.** Nearly all published numbers are for drawing or tracing. No measurement was found of a collision or cloth kernel that reads packed blocks.
- **Repeated corners mean repeated writes.** With 1.5 to 2 copies per corner, a moving mesh writes each position that many times. Forces have to be summed the other way, across copies.
- **Which blocks suit both jobs?** Good blocks for storage are round and full. Good blocks for collision have small boxes. Whether one set can serve both was not tested here.
- **Finer grids for small parts.** One common spacing wastes bits when a scene has a button and a building. Spacings that differ by region would have to agree along the border.
- **Bodies that stretch a lot.** The diagonal rule assumes a known limit on stretch. Soft tissue or tearing cloth may not have one.

## ***Resources***
---
*Read the DGF paper for the format, AMD's animation article for moving meshes, and Kuth and others for the bit tricks.*

- [DGF paper](https://gpuopen.com/download/DGF.pdf) (2024) and [block specification](https://docs.vulkan.org/spec/latest/chapters/VK_AMDX_dense_geometry_format/dense_geometry_format.html): layout, sizes, software tracing cost.
- [Animating geometry with AMD DGF](https://gpuopen.com/learn/animating-geometry-with-amd-dgf/) (September 2025): locked widths, update shader, timings.
- [DGF SuperCompression](https://gpuopen.com/learn/introducing-amd-dgf-supercompression), [SDK page](https://gpuopen.com/dgf) and [standardization post](https://gpuopen.com/learn/amd-dgf-an-open-geometry-compression-standard/) (May 2026).
- [Kuth and others, Towards Practical Meshlet Compression](https://arxiv.org/pdf/2404.06359) (2024) and the [article with shader code](https://gpuopen.com/learn/mesh_shaders/mesh_shaders-meshlet_compression/).
- [Meyer and others, Data-Parallel Decompression of Triangle Mesh Topology](https://coburggraphicslab.github.io/files/Meyer12DPD.pdf) (2012): the CUDA version with scans.
- [Laced Wires](https://diglib.eg.org/bitstream/handle/10.1111/cgf15002/v43i1_12_cgf15002.pdf) (2024): no repeated corners, about 16 bits per triangle for connections, slower to draw.
- [meshoptimizer](https://github.com/zeux/meshoptimizer): meshlet building, codec, common spacing.
- [CuRast](https://arxiv.org/html/2604.21749v2) (April 2026): compressed meshes in CUDA, with matched timings.
- [RXMesh slides](https://www.ece.ucdavis.edu/~ahdhn/files/RXMesh_SIGGRAPH2021.pdf) (2021): patches for mesh processing.
- [QuanTaichi](https://yuanming.taichi.graphics/publication/2021-quantaichi/quantaichi.pdf) (2021) and [Automatic Quantization](https://arxiv.org/pdf/2207.04658) (2022): fewer bits inside a solver.
- **Read only as an abstract:** [Parallel DGF Topology Decompression](https://diglib.eg.org/handle/10.2312/egs20251050) (2025) and [Real-time meshlet decompression](https://www.sciencedirect.com/science/article/abs/pii/S0097849325001335) (2025).
- **Papers disagree with themselves in places.** The DGF paper says its blocks cut L2 misses by 40% to 50%, but its table gives 34% and 37%. Its text says "up to 2.3×" slower, its table 2.4.
- The sizes, gaps, overflow rates and sector counts come from this note's own CPU program in C++, on three made-up meshes. The encoder is simpler than AMD's, and real models will differ.

## ***Related Notes***
---
*Where blocks like these are used, and the GPU tools they are read with.*

- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — How many triangles a tree leaf should hold, and RDNA 4's own packed node.
- [[Wide BVH Construction on GPUs]] — The tree above the blocks.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — The same anchor-and-offset idea for boxes.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Collision trees that could read packed triangles.
- [[Leaf Size for Overlap and Contact Queries]] — Connected patches as tree leaves for cloth contact.
- [[Ray-Tracing-Core Collision Detection]] — Trees whose storage the driver controls.
- [[Cluster Acceleration Structures for Dynamic Geometry]] — Planned: clusters in DirectX and OptiX.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Owning shared corners so that work is not repeated.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — Bounds on motion, useful for width margins.
- [[GPU Data Compression]] — General codecs for whole buffers.
- [[GPU-Native Columnar Encodings]] — Anchors and offsets for database columns.
- [[Stochastic Rounding on GPUs]] — Rounding with noise, so errors cancel out.
- [[Rounding-Error Analysis for GPU Kernels]] — How to bound what rounding does.
- [[Memory Coalescing]] — Why a 128-byte block is a good unit to read.
- [[Shared Memory and Bank Conflicts]] — Where the decoded corners go.
- [[Warp Divergence and Warp-Level Primitives]] — Bit counts and warp-wide minimums.
- [[Parallel Reduction and Scan]] — The scans that bit counts replace.
- [[Roofline Model and Arithmetic Intensity]] — The balance between arithmetic and bandwidth.
