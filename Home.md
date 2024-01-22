Welcome to the scientific wiki!
List of possible EnVar test experiments to improve its performance:
Issues found so far: tendency of too few clouds/two weak precipitation events
- Try pure lagged C-LAEF1k EPS without global members.
- try to run global downscaled EPS members with very short 001 to see if this leads to better increments
- investigate importance of lagged time (right now 00UTC from previous day is combined with latest +3h EPS members to form
- tuning of localization and inflation
- test hybrid instead of pure EnVar?
- add more observations: RADAR/SAT/CONV
- 2m issue in Minimization with LBLVAR the observations are treated as if on lowest model level - consider solution from AROME-RUC
- avoid double usage of 2m discrepancies: Right now the 2m deviations are used in atmosphere and OI soil twice without taking into account the related correction of soil/atmosphere.
 