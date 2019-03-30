`$index->Index( \%point );`\
`$index->Index( \@point );`\
Add a single point to the index

If the point being added already exists in the index and its position has 
changed then the exisiting index entry will be deleted and the point will be 
indexed again.  If its position has not changed then no action will be taken.

---

**`%point`** or **`@point`**\
The point to add to the index

This can be either a hash containing at a minimum a `lat` and a `lon` value 
(both in degrees) or an array giving the point.  See the [**POINTS**](Points) section 
for details.

---

See also [`IndexPoints(…)`](IndexPoints(...))