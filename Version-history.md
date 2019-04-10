* 0.0.8   (2019-04-10)\
Corrected POD links, CPAN release

  * Corrected POD links to use spaces instead of underscores
  * Uploaded to CPAN

* 0.0.7   (2019-04-08)\
Methods can now be called using snake case

  * Added method aliases so that CamelCase methods can also be called using snake_case.

* 0.0.6   (2019-04-05)\
Bug fixes, additional tests

  * **GetIntLatLon(…)**: Fixed off-by-one error at the north pole\
    This affected **Index(…)** and **Search(…)**.
  * **GetIntLat(…)**: Fixed off-by-one error at the north pole
  * More thorough tests
  * Improved documentation

* 0.0.5   (2019-04-04)\
Added methods, enhancements

  * **PointCount( )**: New method
  * **AllPoints( )**: New method
  * **Sweep(…)**: Added `extra_keys` option
  * **Vacuum(…)**: Added `extra_keys` option

* 0.0.4   (2019-04-03)\
Switched from Inline::C to XS for low-level C functions, minor restructuring

  * Switched to XS for C code:\
    Low-level C code is now in `Index.xs`.\
    All references to Inline::C have been removed.
   * Deprecated **DeletePointIndex(…)**  and replaced it with **Unindex(…)**

* 0.0.3 (2019-04-01)\
  Added Vacuum(…), Sweep(…), and tests plus bug fixes and minor enhancements
  * **Sweep(…)**: New method
  * **Vacuum(…)**: New method
  * Added tests
  * **SearchByBounds(…)**: Bug fixes
  * **new(…)**: Added `quiet` option

* 0.0.2 (2019-03-31)\
  Bug fixes and minor enhancements
  * **`Index(…)`**: Fixed bug for points added near (but not at) the north pole
  * **`GetConfiguration(…)`:** Added `supported_key_types`, `supported_code_types`, and `tile_meters` values

* 0.0.1 (2018-03-30)\
  Initial release
