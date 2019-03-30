`$meters = $index->DistanceFrom( \%point_1 );`\
`$meters = $index->DistanceFrom( \@point_1 );`\
Set an initial point to measure distances from

Note that any call to [`Distance(…)`](Distance(...)) and some calls to [`Search(…)`](Search(...)) 
(those using the `radius` or `sort_results` options) will overwrite the 
initial point set with this method.

---

**`%point_1`** or **`@point_1`**\
The point to measure distances from

This can be either a hash containing at a minimum a `lat` and a `lon` value 
(both in degrees) or an array giving the point.  See the [POINTS](Points) section 
for details.

---

Whenever possible, this method will be transparently replaced with an optimized C version.