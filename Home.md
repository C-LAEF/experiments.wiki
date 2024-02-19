******List of possible EnVar test experiments to improve its performance:******
Issues found so far: tendency of too few clouds/two weak precipitation events
1. Get 3D-Var/EnVar in cy48t3/cy49t1 working: Compare jason files (48) and get envar running(AT) /check if it is running (SI), BATOR/IOASSIGN binaries for cy49 needed, OOPS is already existing, namelists/other things for 49?
2. Consolidate pack for atmospheric DA
3. Integrate new cycle in scripting system
- Try pure lagged C-LAEF1k EPS without global members (this was often unstable in early stage of C-LAEF1k). Compare to current setting.
- try to run global downscaled EPS members with very short 001 (cheap 1k EPS) to see if this leads to better increments especially over the mountains.
- Can we add differences from C-LAEF 2.5km instead of global stuff? Would it be feasible?
- investigate importance of lagged time (right now 00UTC from previous day is combined with latest +3h EPS members which leads to varying lagged times during the day; maybe try shifted ensemble instead.
- tuning of localization and inflation (MF setting might be not optimal for us as we do not have radar and have more mountains etc.)
- test hybrid instead of pure EnVar? Would be probably stable with less EPS members, but make control variable extension more complex
- add more observations: RADAR/SAT/CONV/GNSS (VARBC not available in cy46 OOPS -> switch to higher cycle?)
- Find out how EnVar can run on all members efficiently (with ACCORD partners). One OOPS call for everything (ensemble init) enough? 

**not EnVar specific DA tests:**
 1. check B-Matrix (might be corrupt); rerun FESTAT with additional differences from winter
- check observation impact in 3D-Var (results are currently not good for RR in first hours)
- 2m issue in Minimization with LBLVAR=T/F; the observations are treated as if on lowest model level - consider solution from AROME-RUC (updated clim files and LBLVAR=F)
- avoid double usage of 2m increments CANARI+atmo: Right now the 2m deviations are used in atmosphere and OI soil twice without taking into account the related correction of soil/atmosphere in the other branch of DA - this might lead to over correction (not EnVar specific)
******* Observations********
- test radar data in C-LAEF1k (reflectivity first, see also issueboard)
*******surface*******
- 2m diagnostics: check modifications of Jan Masek; where to go? CANOPY+/Geleyn/DIAN/other... (adaptation of exchange coeff. in AROME-RUC)
- snow initialisation? Use AROME-RUC approach? additional satellite data like NESDIS?
- soil DA check observation number compared to ECMWF bufr data (do we use everything?)

***dynamics**** 
- sensitivity to resolution (Nika ARSO)

*******EPS*******
- time lagged EPS: set-up E-Suite for C-LAEF 2.5km to test different settings and verify performance
- flow dependent model perturbations: set-up E-Suite of C-LAEF 2.5km for February 2024)