`@results = $index->Closest( \%point );`\
`$results = $index->Closest( \%point );`\
`@results = $index->Closest( \%point, $number_of_points_desired );`\
`$results = $index->Closest( \%point, $number_of_points_desired );`\
`@results = $index->Closest( \%point, \%options );`\
`$results = $index->Closest( \%point, \%options );`\
`@results = $index->Closest( \%point, $number_of_points_desired, \%options );`\
`$results = $index->Closest( \%point, $number_of_points_desired, \%options );`\
Find the point or points closest to a given point

Note that if you want to find the closest points within a given radius it may be 
faster to use [`Search(…)`](Search(...)) instead.  See the [PERFORMANCE](Performance) section for 
more details.

---

**`%point`**\
The point to search near

This is either a reference to a hash containing at a minimum a `lat` and a 
`lon` value (both in degrees) or a reference to an array giving the point. 
See the [POINTS](Points) section for details.

**`$number_of_points_desired`**\
The number of points that should be returned.

Set to `0` to not restrict the number of points returned or set it > `0` 
to set the maximum number of points to return.

If omitted then this will default to `1`.

**`%options`**\
The parameters for the search (all are optional):

* **`radius`**\
Only return results within this distance (in meters) from search point.

  If no `radius` is specified or the `radius` is set to `Geo::Index::ALL` then 
all points in the index may potentially be returned.

* **`sort_results`**\
Sort results by distance from point

  By default points returned are sorted by distance.  Set this to `0` to not 
sort the returned points.

  Although sorting is not mandatory, performing it is strongly recommended since 
otherwise the set of points returned are not guaranteed to be the closest.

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

  By default, a `post_condition` function that filters out the search point 
is used.  To remove this default function either specify a new one or set 
`post_condition` to "`NONE`".

  See [CONDITIONS](Condition%20functions) for syntax.

* **`user_data`**\
Arbitrary user-supplied data that is passed to the condition functions.

  This can be used to allow the function access to additional data structures.

  See [CONDITIONS](Condition%20functions) for syntax.

**Return value**

In list context the return value is a list of references to the points found or 
an empty array if none were found.

In scalar context the return value is a reference to the aforementioned list or 
`undef` if no results were found.

For each point in the results the distance in meters from it to the search point 
will be stored in the `search_result_distance` entry in the result point's 
hash.  It can be retreived using e.g. `$meters = $$point{search_result_distance};`
