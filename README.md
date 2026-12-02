# LS_DYNA_CU — GPU Crash-Movies (RTX 5090 vs. Standard CPU LS-DYNA)

**Live-Webseite (GitHub Pages):** https://frankurueckert.github.io/LS_DYNA_CU-Crash-Movies/

Öffentliche Film- und Ergebnis-Showcase-Seite unseres Clean-Room-CUDA-FEM-Solvers **`LS_DYNA_CU`** (NVIDIA RTX 5090, FP64 Double Precision) im direkten Vergleich zur 16-Kern-CPU-Referenzrechnung (**AISICO Test #2519**, Meiser Rail 4.0, Opel Corsa B, 100,4 km/h @ 20,1°, 1,15 s / 760.583 Zyklen):

- **16,8× schneller**: **13,4 min** (RTX 5090) vs. **3 h 45 min** (16 CPU-Kerne)
- **DIN EN 16303 Tab. 7 & Tab. 8 bestanden**: `ASI = 0,868` (Messung `0,926`, CPU `0,909`) & `THIV = 23,1 km/h` (Messung `22,6`, CPU `23,4`)
- **24 H.264-MP4-Crashfilme** (alle 6 AISICO-Kameras jeweils als Split-Screen GPU vs. CPU sowie als GPU-Einzelvideo in Zeitlupe & Echtzeit), gerendert in **Blender 5.0 Cycles (OptiX, 64 Samples)**

*(Der Solver-Quellcode liegt separat im privaten Repository `FrankURueckert/LS_DYNA_CU`.)*
