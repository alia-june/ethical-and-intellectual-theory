# Lazara, Vibrance and Colourfulness — Preliminary Comparative Assessment

Lazara, Vibrance by CeeJay.dk, and Colourfulness by bacondither address overlapping problems in digital color enhancement but employ different computational approaches.

Vibrance provides adaptive saturation adjustment. Colourfulness incorporates brightness-aware saturation adjustment, soft gamut limiting and optional dithering. Lazara introduces spatial context through neighboring chromatic evidence, local contrast, tonal conditions and hue relationships.

Source-code examination establishes functional differentiation between the three implementations. It does not establish superior visual quality, computational efficiency or colorimetric accuracy.

## 1. Identified Problems

The preliminary examination identified several weaknesses in Lazara's current implementation:

- **Neutral preservation:** Achromatic pixels can acquire unintended coloration under certain conditions.
- **Gamut management:** Peak compression and channel clamping lack the explicit gamut-headroom calculations present in Colourfulness.
- **Spatial consistency:** Local palette selection introduces directional bias when neighboring candidates have equal evidential weight.
- **Boundary integrity:** Chromatic evidence can migrate across material boundaries that are not distinguishable through local brightness contrast.
- **Control semantics:** Zero-strength recovery settings do not necessarily produce an identity transformation.
- **Highlight protection:** Repeated application of protective coefficients produces a compounded response requiring further characterization.
- **Color-space handling:** The implementation lacks an explicit transfer-function and HDR processing contract.
- **Quantization:** No dedicated dithering mechanism is present.

These issues require correction or qualification through controlled comparative testing.

## 2. Computational Cost and Features

Lazara introduces substantially greater arithmetic and sampling complexity than Vibrance or Colourfulness. Both reference shaders require one color sample per pixel, whereas Lazara requires five in degradation mode and eight in recovery mode at the source-code level.

All three operate within a single rendering pass, without additional persistent render targets, frame history or depth-buffer dependencies.

| Characteristic | Vibrance | Colourfulness | Lazara |
|---|---|---|---|
| Color sample calls | 1 | 1 | 5–8 |
| Arithmetic complexity | Low | Moderate | High |
| Rendering passes | 1 | 1 | 1 |
| Adaptive color enhancement | Yes | Yes | Yes |
| Desaturation | Yes | Yes | Yes |
| Individual RGB balancing | Yes | No | Temperature bias |
| Gamma-aware brightness | No | Yes | No |
| Gamut limiting | No explicit limiting | Explicit | Partial |
| Dithering | No | Yes | No |
| Spatial color analysis | No | No | Yes |
| Local palette selection | No | No | Yes |
| Hue-harmony analysis | No | No | Yes |
| Hue migration | No | No | Yes |
| Tonal reconstruction | No | No | Yes |
| Muddy-region classification | No | No | Yes |
| Diagnostic views | No | No | Yes |

These costs are derived from static source-code analysis. Actual GPU execution times remain unmeasured.

## 3. Practical Application

### Vibrance — General-Purpose Color Enhancement

Vibrance is a lightweight solution for increasing or decreasing color intensity. It preferentially enhances less saturated colors while applying less amplification to already saturated colors.

Its advantages are computational economy, predictable behavior and ease of configuration. It is particularly suitable for everyday gameplay, performance-sensitive applications and scenes that already possess satisfactory tonal and chromatic separation.

Its individual RGB balancing also provides selective color adjustment, including applications for color-vision deficiencies.

Vibrance is most practical when existing color information is satisfactory and its intensity requires adjustment.

### Colourfulness — Gamut-Aware Color Enhancement

Colourfulness addresses saturation adjustment where excessive saturation, brightness distortion and clipping are concerns.

Its gamma-aware brightness estimation, soft limiting and optional dithering make it suitable for controlled color grading, gradient-sensitive imagery and scenes containing strongly saturated colors.

It is most practical when existing color information requires enhancement with consideration for display-range limitations and quantization artifacts.

### Lazara — Contextual Color Reconstruction

Lazara addresses scenes where pointwise saturation adjustment may be insufficient. Its intended applications include washed-out environments, muted vegetation, muddy textures, atmospheric scenes and imagery with weak chromatic separation.

Surrounding color information can influence the reconstruction of an individual pixel. This provides additional corrective and artistic possibilities at the expense of computational economy, configuration simplicity and predictable pointwise behavior.

It is most practical where spatial color relationships are relevant to the desired correction.

### Practical Comparison

| Application | Vibrance | Colourfulness | Lazara |
|---|---|---|---|
| Everyday gameplay | Well suited | Well suited | Conditional |
| Performance-sensitive systems | Well suited | Suitable | Less economical |
| General saturation adjustment | Primary purpose | Primary purpose | Additional capability |
| Controlled color grading | Suitable | Well suited | Conditional |
| Gamut management | Limited | Well suited | Limited |
| Muted and muddy environments | Saturation enhancement | Gamut-aware enhancement | Contextual reconstruction |
| Local palette reconstruction | Not supported | Not supported | Supported |
| Artistic tonal reconstruction | Not supported | Not supported | Supported |
| Configuration simplicity | High | High | Lower |

## Overall Assessment

The three shaders reflect different design priorities. Vibrance emphasizes computational economy, Colourfulness emphasizes controlled chromatic displacement, and Lazara investigates spatially contextual color reconstruction.

Lazara should not necessarily replace either shader. Where a pointwise operator produces the desired result, additional computational expense is unnecessary.

The practical justification for Lazara depends on whether spatially informed color reconstruction provides sufficient visual benefit to warrant its associated processing costs and additional failure modes.

That question remains unresolved pending controlled visual comparisons, numerical analysis and GPU benchmarking. No claim of superiority is being made at this stage.
