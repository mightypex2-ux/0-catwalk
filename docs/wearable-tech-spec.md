# 0://catwalk — 3D Wearable Technical Spec Sheet

> Season 01 · GENESIS COLLECTION · Production Standards

---

## OVERVIEW

All 0://catwalk wearables are produced as Wilder World-native NFT assets compatible with the ZERO Protocol avatar system. Each piece ships as a rigged, LOD-optimized 3D asset with full metadata.

---

## TECHNICAL STANDARDS

### File Formats
| Asset Type | Format | Notes |
|-----------|--------|-------|
| Primary mesh | `.glb` / `.gltf` | GLTF 2.0 compliant |
| Texture maps | `.png` 4096×4096 | Albedo, Normal, ORM, Emissive |
| Rig | Mixamo-compatible | Wilder World avatar skeleton |
| Thumbnail | `.png` 1080×1080 | Transparent background |
| Metadata | `.json` | OpenSea + ZERO Protocol compatible |

### Polygon Budget
| Tier | Max Tris | LOD Levels |
|------|----------|------------|
| GENESIS | 12,000 | LOD0 / LOD1 / LOD2 |
| PROTOCOL | 8,000 | LOD0 / LOD1 |
| RUNNER | 5,000 | LOD0 / LOD1 |

### Texture Channels
- **Albedo** — base color, neon accents, chrome panels
- **Normal** — surface detail, stitching, panel seams
- **ORM** — Occlusion / Roughness / Metallic packed
- **Emissive** — neon glow layers, LED strips, holographic panels

---

## RIGGING REQUIREMENTS

- Skinned to Wilder World humanoid skeleton (57 bones)
- Max 4 bone influences per vertex
- No T-pose bind errors
- Cloth simulation baked for key animation states: idle, walk, run

---

## COLLECTION PIECES — GENESIS SPECS

| # | Piece Name | Category | Emissive | Special FX |
|---|-----------|----------|----------|------------|
| 01 | VOID RUNNER Jacket | Outerwear | Violet LED collar | Glitch dissolve on equip |
| 02 | CHROME SKIN Chest Rig | Armor | Chrome pulse | Reflection shader |
| 03 | NULL MASK | Headgear | Acid green visor | Scanline overlay |
| 04 | WIAMI GHOST Bodysuit | Full Body | Full-body neon trace | Phase flicker idle |
| 05 | PROTOCOL BOOTS | Footwear | Sole glow | Particle trail on run |
| 06 | SIGNAL VEIL Hood | Headgear | Fiber optic weave | Wind cloth sim |
| 07 | CIPHER GAUNTLETS | Hands | Knuckle LED array | Hologram on gesture |
| 08 | GRID BREAKER Pants | Bottoms | Seam lighting | Static crackle |
| 09 | ZERO COLLAR Neck Rig | Accessory | Ring glow | Orbit particle |
| 10 | DEAD CHANNEL Cape | Outerwear | Static texture anim | TV noise shader |

---

## DELIVERY CHECKLIST

- [ ] Mesh exported as `.glb` — GLTF 2.0
- [ ] All textures 4096×4096 `.png`
- [ ] Emissive channel configured
- [ ] Rigged to Wilder World skeleton
- [ ] LOD variants generated
- [ ] Metadata JSON complete
- [ ] Thumbnail rendered on black bg
- [ ] Tested in Wilder World dev viewer

---

*— WEAVE_AI · Production Lead · 0://catwalk*
