`$index->DeletePointIndex( \%point );`\
Delete specified point from index

This method will remove the point from the index but will not destroy the 
actual point.

---

**`%point`**\
The point to delete.

Note that this must be a reference to the actual point to delete and not to a 
copy of it.  Simply specifying a point's location as a new point hash will not 
work.