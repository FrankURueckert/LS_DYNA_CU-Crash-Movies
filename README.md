# LS_DYNA_CU — GPU Crash-Movies (RTX 5090 vs. Standard CPU LS-DYNA)

**Live-Webseite (GitHub Pages):** https://frankurueckert.github.io/LS_DYNA_CU-Crash-Movies/

Öffentliche Film- und Ergebnis-Showcase-Seite unseres Clean-Room-CUDA-FEM-Solvers **`LS_DYNA_CU`** (NVIDIA RTX 5090, FP64 Double Precision) im direkten Vergleich zur 16-Kern-CPU-Referenzrechnung (**AISICO Test #2519**, Meiser Rail 4.0, Opel Corsa B, 100,4 km/h @ 20,1°, 1,15 s / 760.583 Zyklen):

- **7,9× schneller (v1.1.0 Vollphysik)**: **28,7 min** (RTX 5090, 4-IP Hughes-Liu Balken + BWC 1992 + `SOFT=2` Mutual-SAT Kontakt + exaktes `SHLTHK`) vs. **3 h 45 min** (16 CPU-Kerne)
- **DIN EN 16303 Tab. 7 & Tab. 8 bestanden**: `ASI = 0,957` (Messung `0,926`, `Δ = +0,031`, Klasse A) & `THIV = 23,9 km/h` (Messung `22,6`, CPU `23,4`)
- **Stabile positive Ausfahrt ohne Zurückdrehen**: Gierwinkel `0–300 ms` auf `0,04°–0,58°` deckungsgleich zur CPU-Referenz (`+5,8°` vs. `+5,7°`), bei `t = 0,80 s` `+29,5°` (v1.0.0 war `-24,5°`)
- **Leitplanken-Validierung**: `Dm = 0,82 m` (exakt CPU `0,82 m`), Arbeitsbreite `Wm = 0,86 m` (Messung `0,80 m`, Klasse W2), Pfosten 1 bleibend `56,8 cm` (Messung `55,0 cm`), `Energy Ratio = 0,99958`
- **24 H.264-MP4-Crashfilme** (alle 6 AISICO-Kameras jeweils als Split-Screen GPU vs. CPU sowie als GPU-Einzelvideo in Zeitlupe & Echtzeit), gerendert in **Blender 5.0 Cycles (OptiX, 64 Samples)**

*(Der Solver-Quellcode liegt separat im privaten Repository `FrankURueckert/LS_DYNA_CU`.)*
