# Rainy Crossing GI & Reflection WebGL2 Sandbox

**Live Demo:** https://yzhao-vivo.github.io/wet-city-gi-reflection-demo/

Self-contained WebGL2 (GLSL ES 3.00) prototype comparing real-time world-space GI & specular reflection algorithms across an expanded **4-corner, 152-building** rainy urban intersection (`16×16` 2D spatial grid + `256×128×256 m` 3D volume):

- **VTR + Noise Fix (Opt. Global SDF)**: UE 5.6 Adaptive / Variable Tracing Rate (`2×2` → `4×2` → `4×4` → `8×4` at `DF=2`) with `4×2` Rank-Tile Atlas execution, `8×4` warp-coherent 8-slot rank culling (Fix 1), zero-tap Pass 1 `3×84`-byte `RGBA8` quad-derivative edge/silhouette pre-encoding (Fix 2), closed-form 5-op `GF(2)` active-slot resolve snap, GGX tail trim, footprint mip bias, and VTR-compensated YCoCg temporal accumulation.
- **VTR Raw (Naive)**: Uncompensated VTR baseline showing high-roughness resolve starvation and temporal clamp boiling.
- **Fixed DF=2 Opt. Global SDF & Stock UE 5.6 Global SDF**: Paged 3D Global Distance Field sphere-tracing baselines.
- **Candidate 1**: `RGBA32UI` Hierarchical Bitmask-DDA (`32 m → 16 m → 8 m → 2.0 m`) + SHaRC + temporal accumulation.
- **Candidate 2**: Dual Bitmask-DDA + 3D Mip-Cone Anisotropic Voxel Cone Tracing (zero spatial/temporal denoiser).
- **Candidate 3**: 2D `64×64` Octahedral Light-Field Probe Secant Depth-Parallax.
- **2-Bounce Analytic Monte Carlo Path-Traced Reference**.
