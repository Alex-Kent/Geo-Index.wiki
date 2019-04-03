`@results     = $index->SearchByBounds( \@bounds, \%options );`\
`@results     = $index->SearchByBounds( \%bounds, \%options );`\
`$results_ref = $index->SearchByBounds( \@bounds, \%options );`\
`$results_ref = $index->SearchByBounds( \%bounds, \%options );`\
Search index for points within a given bounding box

The points returned are those that lie between the specified latitudes and 
longitudes.  The four corners form a rectangle only when using certain map 
projections such as [equirectangular](https://en.wikipedia.org/wiki/Equirectangular_projection) 
or [mercator](https://en.wikipedia.org/wiki/Mercator_projection) (including 
[pseudo-mercator](https://en.wikipedia.org/wiki/Web_Mercator_projection) 
a.k.a. web mercator as used by slippy maps).  If you are using a projection 
that does not have horizontal lines of latitude and vertical lines of longitude 
and you want the results to lie within and/or fill a rectangle on your map then 
your code will need to perform the appropriate bounds adjustment and point 
filtering itself.

---

**`@bounds`** or **`%bounds`**\
The search boundaries

This can be specified either as a list or a hash.  Any of the following are 
acceptable:

    `( _w_val_, _s_val_, _e_val_, _n_val_ )`
    `( 'south' => _s_val_, 'north' => _n_val_, 'west' => _w_val_, 'east' => _e_val_ )`
    `( 's' => _s_val_, 'n' => _n_val_, 'w' => _w_val_, 'e' => _e_val_ )`
    `( 'S' => _s_val_, 'N' => _n_val_, 'W' => _w_val_, 'E' => _e_val_ )`

`_s_val_` and `_n_val_` are the south and north latitudes of the bounding 
box and `_w_val_` and `_e_val_` are its west and east longitudes (all values 
are in degrees).  For the list form the order matches that used by PostGIS, 
shapefiles, and GeoJSON but be aware that the order of the fields is not 
standardized.

**`%options`**\
The parameters for the search (all are optional):

Note that none of the below options have any effect when `quick_results` is 
specified.

* **`max_results`**\
Return at most this many results.

* **`condition`**\
Reference to additional user-supplied code to determine whether each point 
should be included in the results.

  Note that unlike with the other search methods there is only a single condition 
function.  Instead of the `$_search_point`, the second parameter to the 
condition function is a reference to the bounding box in list form (as described 
above for `@bounds`).  Lastly, since "distance from search point" makes no 
sense in the context of a bounding box, none is provided to the function.

  See **[[Condition functions]]** for syntax.

* **`user_data`**\
Arbitrary user-supplied data that is passed to the condition function.

  This can be used to allow the function access to additional data structures.

  See **[[Condition functions]]** for syntax.

* **`quick_results`**\
Return the raw preliminary results.  (no result filtering is done)

  Normally when a search is performed the raw results are filtered to ensure that 
they lie within the bounds and the condition function is applied to each result 
point.  This process can be slow when there are large numbers of points in a 
result set.  Specifying this option skips those steps and can make searches 
faster.
      
  When this option is active then instead of returning a list of points the 
`SearchByBounds(…)` method will return a list of lists of points (some 
of which may be `undef`).  The results are guaranteed to contain all points 
within the requested bounds but additional points outside of the requested 
bounds will likely be returned as well.

  When iterating over the arrays be sure to check whether a list element is `undef` 
before trying to deference it.

  An example of returned quick results (in scalar context); **[POINTs](Points)** are references 
to different points:

  `[ [ POINT, POINT, POINT ], [ POINT, POINT ], undef, [ POINT, POINT ] ]`

  To be clear, when this option is active rough bounds limiting is done but there 
is no filtering done and no bound checks are actually performed.
      
   See the **[[Performance]]** section for a discussion of this option and when 
to use it.

* **`tile_adjust`**\
Manual adjustment for tile size (signed integer, default is `0`)

  Values `< 0` use smaller tiles, values `   0` use larger tiles.  Each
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
