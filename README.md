# Channel-Estimation-Errors-and-Their-Impact-on-Irregular-Array-Performance-in-Massive-MIMO

1) Project Overview
This project evaluates how channel estimation errors affect the perceived gains of irregular antenna arrays in uplink massive MIMO. We model spherical LoS propagation, include mutual coupling via a Method-of-Moments (MoM) impedance matrix, estimate channels with least-squares (LS) pilots, and compare MRC and ZF combiners using Monte-Carlo simulations.
Key finding: under LS estimation, irregular arrays don’t outperform regular arrays; they often do worse.

2) System Model (what we simulate)
	Base Station (BS): N=200half-wave dipoles at f=60" GHz" 
	Arrays:
	Regular: uniform λ/2spacing
	Irregular: Tchebyshev-like spacing with wider average aperture (e.g., 2λaverage)
	Users: K∈{20,40,60}, uniformly random in a 120° sector, radius 5–200 m
	Channel: spherical LoS (amplitude 1/r, phase e^(-j2πr/λ)), mutual coupling via MoM ⇒ coupling matrix Γ
	Estimation: LS with orthogonal pilots, noise-limited
	Detection: MRC and ZF linear combiners
	Metric: Per-user SINR + NMSE maps (estimation quality proxy)
(High-level aligns with the PPT & paper.)

3) How to Run
Requirements
	1.MATLAB (R2021a+ recommended)
	2.No toolboxes strictly required (pure MATLAB numerics)
Quickstart
	1.Put your script below into code/main_sim.m.
	2.From MATLAB, run:
	cd code
	run('main_sim.m')
	3.The first run computes MoM Zfor both arrays (slow) and caches it to Z_mom_N200.mat. Later runs will load the cache.
Optional speed knobs
	In main_sim.m, reduce:
	numSpatial (e.g., 60) and numNoise (e.g., 10) for faster MC
	segmentsPerDipole (e.g., 5) to speed MoM (less accurate)
	Switch mode = 'useProvidedZ' and pre-place a Z_mat.mat to skip MoM.

4) What the MATLAB code does (step-by-step)
The provided script orchestrates three figure families and the MoM coupling:
	1.Build arrays
	generate_tcheby_positions creates regular and irregular x-coordinates.
	davg_reg = λ/2, davg_irreg = 2λ; irregular uses a Tchebyshev-like taper via alpha_irreg.
	2.Mutual coupling (MoM)
	MoM_Z_thinwire(...) constructs a segment-based thin-wire MoM and returns an N×N impedance Z.
	Convert to coupling matrix Γ=(Z_s+Z_t)(Z_t I+Z)^(-1).
	Cache result in Z_mom_N200.mat.
	3.NMSE Maps (Fig. 1)
	Sweep a coarse (x,y) grid over the sector, build single-UE channels, apply Γ, and compute normalized NMSE proxy.
	Plot regular vs irregular maps (jet colormap).
	4.Average E{SINR} vs SNR and K (Fig. 2)
	For each K∈{20,40,60}and SNR, draw many random UE sets.
	Build multi-UE channels, apply LS estimation noise, form MRC and ZF weights, compute and average SINR.
	Normalize by a regular-array ideal baseline (small MC).
	Plot dashed (regular) vs solid (irregular) curves for MRC and ZF.
	5.Per-UE SINR gain map (Fig. 3, ZF)
	With K=20and SNR=0 dB, place a probe UE on the grid with K-1random co-users.
	Compute ratio SINR(irregular)/SINR(regular) and display in dB.
The functions spherical_channel_multiUE, random_UEs_in_sector, and sanitize_and_db support the above flow.

5) Key Results (what to look for in the figures)
•	Fig. 1 – NMSE maps:
Estimation error (NMSE) varies spatially; irregular shows larger and more uneven NMSE than regular, especially away from broadside and at larger ranges—driven by non-uniform spacing + coupling + LS noise. 
•	Fig. 2 – E{SINR} vs SNR (MRC/ZF):
With ideal estimation, irregular can look attractive (ZF).
With LS, irregular loses its edge; regular often yields higher SINR, and the gap widens at high SNR where residual interference dominates. ZF is brittle to CSI errors. 
•	Fig. 3 – Per-UE SINR gain map (ZF, K=20, 0 dB):
Under LS, the irregular/regular gain ratio ≲ 0 dB across most of the sector—i.e., no net advantage; sometimes worse than regular. 
Bottom line: In realistic conditions with noisy pilots, regular arrays are more reliable than irregular layouts for multiuser separation, particularly for ZF.

6) Why this happens (intuition)
	1.Phase sensitivity: Wide/irregular spacings make small distance/phase errors from LS estimation translate into large spatial phase mismatches, breaking interference nulls.
	2.ZF brittleness: ZF inverts H ̂; errors amplify, so interference isn’t properly canceled.
	3.Coupling variability: Irregular geometries yield non-uniform element patterns; LS doesn’t exploit structure → noisier per-element estimates.

7) Reproducing the figures
•	Fig. 1 (NMSE maps): Run main_sim.m; first figure window (Fig1: NMSE maps).
•	Fig. 2 (E{SINR} vs SNR, MRC & ZF): Second figure window (Fig2: SINR vs SNR), dashed = regular, solid = irregular.
•	Fig. 3 (Per-UE gain map): Third figure window (Fig3: SINR gain map).

8) Parameters you may want to tweak
•	Geometry: alpha_irreg, davg_irreg, davg_reg, N
•	Scenario: K_list, SNRdB_vec, sector radii/angle
•	Estimation: pilot length (tau_p = K in the script), noise level
•	MoM fidelity: segmentsPerDipole, dipole_length, dipole_radius

9) future work
	1.Runtime: MoM for N=200with segmentation is compute-heavy (first run only).
	2.Estimator: We use LS; more advanced estimators (MMSE, Bayesian, structured) may recover some irregular-array benefit.
	3.Hardware: Effects like RF chains, quantization, and calibration are not modeled.
	4.2D/3D arrays: Current code is 1D linear; extensions are straightforward but not included.

10) Result Discussion (Summary)
•	NMSE Maps (Fig. 1):
The irregular array shows higher and uneven NMSE compared to the regular array.
This means channel estimation errors vary more across space due to irregular spacing and mutual coupling effects. Regular arrays maintain more uniform estimation accuracy.
•	E{SINR} vs SNR (Fig. 2):
o	For MRC, both arrays perform similarly at low SNR, but the regular array achieves better SINR at higher SNR values.
o	For ZF, the regular array clearly outperforms the irregular one under LS estimation. Irregular geometry amplifies channel estimation errors, reducing interference suppression efficiency.
•	Per-UE SINR Gain Map (Fig. 3):
The SINR gain (irregular/regular) is mostly ≤ 0 dB, indicating no advantage of irregular arrays when estimation errors are present. Some edge regions even show performance loss.
•	Overall Conclusion:
Under realistic LS channel estimation, irregular arrays lose their theoretical performance benefit.
Regular arrays are more stable and robust to noise and channel estimation errors, especially for ZF detection, which is highly sensitive to CSI accuracy.


   

   







