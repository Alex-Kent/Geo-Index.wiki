`@results     = $index->Search( \%point, \%options );`\
`$results_ref = $index->Search( \%point, \%options );`\
Search index for points near a given point

---
 
**`%point`**\
The point to search near

This is either a reference to a hash containing at a minimum a `lat` and a 
`lon` value (both in degrees) or a reference to an array giving the point.  
See the [POINTS](Points) section for details.

**`%options`**\
The parameters for the search (all are optional):

Note that except for `radius`, none of the below options have any effect when 
`quick_results` is specified.

* **`radius`**\
Only return results within this distance (in meters) from search point.

  If no `radius` is specified or the `radius` is set to `Geo::Index::ALL` then 
all points in the index will be returned.

  When `quick_results` is specified then all points within the specified 
radius will be returned (additional points outside the radius may also 
be returned).

* **`sort_results`**\
Sort results by distance from search point before filtering and returning them.

* **`max_results`**\
Return at most this many results.

  Unless sorting is also requested these are not guarenteed to be the closest 
results to the search point.

* **`pre_condition`**\
Reference to additional user-supplied code to determine whether each point 
should be included in the results.

  This code is run before the distance from the search point to the result point 
has been calculated.

  See [CONDITIONS](Condition%20functions) for syntax.

* **`post_condition`**\
Reference to additional user-supplied code to determine whether each point 
should be included in the results.

  This code is run after the distance from the search point to the result point 
has been calculated.

  See [CONDITIONS](Condition%20functions) for syntax.

* **`user_data`**\
Arbitrary user-supplied data that is passed to the condition functions.

  This can be used to allow the function access to additional data structures.

  See [CONDITIONS](Condition%20functions) for syntax.

* **`quick_results`**\
Return the raw preliminary results.  (no result filtering is done)

  Normally when a search is performed the raw results have their distances 
computed and are filtered against the search radius and the condition functions.  
This process can be very slow when there are large numbers of points in a result 
set.  Specifying this option skips those steps and can make searches several 
orders of magnitude faster.

  When this option is active then instead of returning a list of points the 
[`Search(...)`](Search((...)) method will return a list of lists of points (some of which 
may be `undef`).  If a `radius` was specified then the results returned will 
contain all the points within that radius.  Additional points outside of the 
search radius will likely be returned as well.

  When iterating over the arrays be sure to check whether a list element is `undef` 
before trying to deference it.

  An example of returned quick results (in scalar context); [POINTs](Points) are references 
to different points:

  `[ [ POINT, POINT, POINT ], [ POINT, POINT ], undef, [ POINT, POINT ] ]`

  To be clear, when this option is active rough radius limiting is done but there 
is no filtering done, no distances are computed, and no sorting is performed.

  See the [PERFORMANCE](Performance) section for a discussion of this option and when to use it.

* **`tile_adjust`**\
Manual adjustment for tile size (signed integer, default is `0`)

  Values `< 0` use smaller tiles, values `> 0` use larger tiles.  Each 
increment of `1` doubles or halves the tile size used.  For example, set to 
`-1` to use tiles half the normal size in each direction.

  This option can be a bit counter-intuitive.  Although using smaller tiles will 
result in fewer points that need to be checked or returned it will also lead to
a larger number of tiles that need to be processed.  This can slow things down 
under some circumstances.  Similarly using larger tiles results in more points 
spread over fewer tiles.   What adjustment (if any) will result in the highest 
performance is highly dependent on both the search radius and on the number and 
distribution of the indexed points.  If you adjust this value be sure to 
benchmark your application using a real dataset and the parameters (both typical 
and worst-case) that you expect to use.

**Return value**

In list context the return value is a list of references to the points found or 
an empty array if none were found.

In scalar context the return value is a reference to the aforementioned list or 
`undef` if no results were found.

See above section for the results returned when the `quick_results` option is 
active.
