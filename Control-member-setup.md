# Which member do we need 

(not necessarily all at the same time!!!!)

1. REF: Controlrun as it is in February 2024 including new B-Matrix
2. REF + old B-Matrix
3. REF + Radar refl. Assimilation
4. REF + GNSS -> https://github.com/C-LAEF/claef_1k/issues/54
5. REF + full assim (Sat, GNSS, etc.) excl. radar
6. REF + LHN 
7. REF + Radar refl + dow assimilation
8. REF + modified dyn setup (-> cubic or quadratic truncation?)
9. REF + CANOPY [incl. mod. diag]
10. REF + full assim + radar
11. REF + full assim + radar using EnVar ? 

## Add informations required for the different member
- New B-Matrix can be found here: /home/kii/AROME/results/CLAEF1km_FESTAT_new2

# Logfile
 - 11.3.2024 09 UTC: Member 01 with old B-Matrix switched off.
 - 22.2.2024 09 UTC: Member 01 was run with all the perturbations. Fixed in 9 UTC run, and first guess from Member 00 is used to start from identical initial conditions.
 - 20.2.2024 6 UTC: Member 00 now with new BMatrix, Member 01 with old BMatrix. Both initialized with same surface/atmosphere from 3 UTC run of the control Member. VARBC files from Controlmember copied to Member 01
