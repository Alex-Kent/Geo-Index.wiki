`%configuation = $index->GetConfiguration( );`\
Returns the running configuration of the Geo::Index object.

---

The return value is a hash with the following entries:

* **`key_type`** - The key type in use:

  '`text`' for text keys (e.g. '`12:345,6789`')

  '`numeric`' for 64-bit numeric keys

  '`packed`' for 64-bit numeric keys packed into an 8-byte string

* **`code_type`** - The type of back-end code in use:

  '`perl`' for Perl functions

  '`float`' for C functions mostly using `float` values.

  '`double`' for C functions mostly using `double` values.

* **`levels`** - Number of levels in index (excluding the global level)

* **`planetary_radius`** - Average planetary radius (in meters)

* **`polar_circumference`** - Polar circumference (in meters)

* **`equatorial_circumference`** - Equatorial circumference (in meters)

* **`size`** - Number of points currently indexed
