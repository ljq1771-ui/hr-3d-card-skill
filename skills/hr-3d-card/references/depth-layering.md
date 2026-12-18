# 5-Layer Depth & Foil Mask Specification

Pack the WebGL control texture as RGB (`R = Depth`, `G = Foil Specularity`, `B = 128`), and export a pure grayscale (`R = G = B = Depth`) PNG for physical lenticular printing shops.

## 5-Tier Depth Elevation Scale (`0.00` .. `1.00`)

| Tier | Depth Value | Target Elements | Notes |
| :--- | :--- | :--- | :--- |
| **1. Recessed Prism Base** | `0.08` | Studio wall, sky, outer background | Deepest layer; receives maximum rainbow holographic & starlight glitter effect |
| **2. Mid-Back Elements** | `0.28 ~ 0.38` | Carved chair, crown spikes, background ink silhouettes | Separated from wall so subject floats cleanly in front |
| **3. Subject & Card Frame** | `0.62 ~ 0.78` | Polaroid border (`0.62`), outfit (`0.68`), head/hair (`0.76`), face center (`0.82`) | Use smooth radial/elliptical falloffs (`SmoothStep`) to avoid flat cardboard cutouts |
| **4. Foreground Props & Hands** | `0.85 ~ 0.90` | Clasped hands, held props (e.g., flintlock pistol), wide sleeves | Gives strong "pop-out" stereoscopic presence when tilted |
| **5. Topmost Relief & Foil** | `0.95 ~ 0.98` | Puff-paint doodles, metallic signatures (`IDoraryh †`), painted birds/flowers | Set `foil` (`G` channel) to `0.85 ~ 0.96` for dynamic specular sweep |

## Smoothing & Anti-Tearing Rules

- Always run **3-pass separable box/Gaussian blur** (radius `5`–`6` px on `420x666`) on the raw depth buffer before encoding. Sharp step edges cause ugly pixel stretching during 18-step parallax raymarching.
- After smoothing, re-inject crisp elevation on high-foil strokes (`if foil > 0.42: depth = max(depth, 0.68 + 0.28 * foil)`) so topmost signatures and 3D paint strokes stay razor-sharp.
- Keep `web_map.jpg` compact (`160x254`, JPEG quality `76`) — linear WebGL texture filtering interpolates the smooth depth gradient cleanly.
