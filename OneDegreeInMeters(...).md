`( $meters_ns, $meters_ew ) = $index->OneDegreeInMeters( $latitude_radians );`\
Returns length in meters of one degree (N/S and E/W) at given latitude

Values are approximate.  The diameters are those for an oblate spheroid but 
the math assumes a sphere.  As one approaches the poles these values get 
heavily distorted; code that uses them needs to take this into account.

---

**`$latitude_radians`** - The latitude in radians

**Return value**\
The return value is an array containing the width and height in meters of one degree at the 
given latitude:\
    `( `*`meters_ns`*`, `*`meters_ew`*` )`

