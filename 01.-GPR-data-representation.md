## Survey configurations

- **CO**: common-offset reflection survey (special case is zero-offset)
- multi-offset:
    - **CMP**: common midpoint survey 
    - **WARR**: wide-angle relfection and refraction (transmitter fix)
    - **MO**: multifold GPR survey: multi-offset survey performed at each stations
- transillumination survey (cross-boreholes GPR survey):
    - **ZOP**: zero-offset profiling 
    - **MOG**: multi-offset gather

## Coordinates

pyGPR uses two reference system to display GPR data:

* A coordinate reference system (CRS) that can be geopgraphic (WGS84), projected (UTM) 
or local. The trace positions/coordinates are expressed in this system.
* A local coordinate reference system for 2D or 3D data ploting.


'slot' = class attributes

![crs_units_etc](https://github.com/emanuelhuber/pyGPR/assets/12541363/273d53e5-5921-4835-9e17-9b0ae9c16389)

