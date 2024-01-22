**List of possible EnVar test experiments to improve its performance:**
Issues found so far: tendency of too few clouds/two weak precipitation events
- Try pure lagged C-LAEF1k EPS without global members (this was often unstable in early stage of C-LAEF1k).
- try to run global downscaled EPS members with very short 001 to see if this leads to better increments especially over the mountains.
- investigate importance of lagged time (right now 00UTC from previous day is combined with latest +3h EPS members which leads to varying lagged times during the day; maybe try shifted ensemble instead.
- tuning of localization and inflation (MF setting might be not optimal for us as we do not have radar and have more mountains)
- test hybrid instead of pure EnVar? 
- add more observations: RADAR/SAT/CONV/GNSS (VARBC not available in cy46 OOPS -> switch to higher cycle?) 

**not EnVar specific tests:**
- 2m issue in Minimization with LBLVAR; the observations are treated as if on lowest model level - consider solution from AROME-RUC (updated clim files)
- avoid double usage of 2m discrepencies: Right now the 2m deviations are used in atmosphere and OI soil twice without taking into account the related correction of soil/atmosphere in the other branch of DA - this might lead to over correction (not EnVar specific)
 