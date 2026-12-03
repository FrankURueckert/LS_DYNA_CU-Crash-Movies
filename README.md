# LS_DYNA_CU — GPU Crash-Movies (RTX 5090 vs. Standard CPU LS-DYNA)

**Live-Webseite (GitHub Pages):** https://frankurueckert.github.io/LS_DYNA_CU-Crash-Movies/

Öffentliche Film- und Ergebnis-Showcase-Seite unseres Clean-Room-CUDA-FEM-Solvers **`LS_DYNA_CU`** (NVIDIA RTX 5090, FP64 Double Precision) im direkten Vergleich zur 16-Kern-CPU-Referenzrechnung (**AISICO Test #2519**, Meiser Rail 4.0, Opel Corsa B, 100,4 km/h @ 20,1°, 1,15 s / 760.583 Zyklen):

- **6,8× schneller (v1.2.0 Vollphysik)**: **33,2 min** (RTX 5090, 4-IP Hughes-Liu Balken + BWC 1992 + exakter 3D-`SOFT=2`-Segmentkontakt mit Multi-Cell-Hash + exaktes `SHLTHK`) vs. **3 h 45 min** (16 CPU-Kerne)
- **DIN EN 16303 Tab. 7 & Tab. 8 bestanden**: `ASI = 0,971 @ 160,1 ms` (Messung `0,926`, `Δ = +0,045`, `Δt = -49,9 ms`, Klasse A) & `THIV = 24,0 km/h @ 138,1 ms` (Messung `22,6`, CPU `23,4`)
- **Exakte Ausfahrt-Gierwinkel-Trajektorie (`t ≤ 0,82 s`, Mess-Ausreißer abgeschnitten)**: Bei `t = 0,80 s` **`+14,46°`** (`Δ = -0,69°` zur realen Messung `+15,15°`!), **`RMSE = 3,17°` & `MAE = 2,69°` — besser als CPU (`3,56°` / `3,12°`)** und 20× genauer als v1.1.0 (`+29,45°`)
- **Leitplanken-Validierung**: `Dm = 0,83 m` (CPU `0,82 m`), Arbeitsbreite `Wm = 0,88 m` (Messung `0,80 m`, Klasse W2), **Pfosten 1 bleibend `55,5 cm`** (Messung **`55,0 cm`**, CPU `56,0 cm`), deformierte Holmlänge `17,3 m` (Messung `16,0 m`, CPU `18,1 m`), `Energy Ratio = 1,00068`
- **24 H.264-MP4-Crashfilme** (alle 6 AISICO-Kameras jeweils als Split-Screen GPU vs. CPU sowie als GPU-Einzelvideo in Zeitlupe & Echtzeit), gerendert in **Blender 5.0 Cycles (OptiX, 64 Samples)**

*(Der Solver-Quellcode liegt separat im privaten Repository `FrankURueckert/LS_DYNA_CU`.)*
