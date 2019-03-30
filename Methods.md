# METHODS

Click on any method name for more details.
## [new(…)](method_new)
**[`$index = Geo::Index->new()`;](method_new)**\
Create a new empty index using default options:\
Radius and circumferences are those of Earth, `levels` is set to 20 (~40 m index resolution).

**[`$index = Geo::Index->new( \@points );`](method_new)**\
Create a new index using default options and populate it with the given points.

**[`$index = Geo::Index->new( \%options );`](method_new)**\
Create a new empty index using specified options.

**[`$index = Geo::Index->new( \@points, \%options );`](method_new)**\
Create a new index using specified options and populate it with the given points.

## [IndexPoints(…)](method_IndexPoints)
**[`$index->IndexPoints( \@points );`](method_IndexPoints)**\
Add points in list to the index

## [Index(…)](method_Index)
**[`$index->Index( \%point );`](method_Index)**\
**[`$index->Index( \@point );`](method_Index)**\
Add a single point to the index

## [DeletePointIndex(…)](method_DeletePointIndex)
**[`$index->DeletePointIndex( \%point );`](method_DeletePointIndex)**\
Delete specified point from index

## [Search(…)](method_Search)
**[`@results     = $index->Search( \%point, \%options );`](method_Search)**\
**[`$results_ref = $index->Search( \%point, \%options );`](method_Search)**\
Search index for points near a given point

## [SearchByBounds(…)](method_SearchByBounds)
**[`@results     = $index->SearchByBounds( \@bounds, \%options );`](method_SearchByBounds)**\
**[`@results     = $index->SearchByBounds( \%bounds, \%options );`](method_SearchByBounds)**\
**[`$results_ref = $index->SearchByBounds( \@bounds, \%options );`](method_SearchByBounds)**\
**[`$results_ref = $index->SearchByBounds( \%bounds, \%options );`](method_SearchByBounds)**\
Search index for points within a given bounding box

## [Closest(…)](method_Closest)
[`@results     = $index->Closest( \%point, $number_of_points_desired, \%options );`](method_Closest)\
[`$results_ref = $index->Closest( \%point, $number_of_points_desired, \%options );`](method_Closest)\
Find the point or points closest to a given point

## [Farthest(…)](method_Farthest)
[`@results     = $index->Farthest( \%point, $number_of_points_desired, \%options );`](method_Farthest)\
[`$results_ref = $index->Farthest( \%point, $number_of_points_desired, \%options );`](method_Farthest)\
Find the point or points farthest from a given point

## [Distance( ... )](method_Distance)
[`$meters = $index->Distance( \%point_1, \%point_2 );`](method_Distance)\
[`$meters = $index->Distance( \@point_1, \@point_2 );`](method_Distance)\
[`$meters = $index->Distance( \%point_1, \@point_2 );`](method_Distance)\
[`$meters = $index->Distance( \@point_1, \%point_2 );`](method_Distance)\
Returns the distance in meters between two points

## [DistanceFrom( ... )](method_DistanceFrom)
[`$meters = $index->DistanceFrom( \%point_1 );`](method_DistanceFrom)\
[`$meters = $index->DistanceFrom( \@point_1 );`](method_DistanceFrom)\
Set an initial point to measure distances from

## [DistanceTo( ... )](method_DistanceTo)
[`$meters = $index->DistanceTo( \%point_2 );`](method_DistanceTo)\
[`$meters = $index->DistanceTo( \@point_2 );`](method_DistanceTo)\
Returns the distance in meters between the specified point and the one set 
earlier with [`DistanceFrom(...)`](method_DistanceFrom).

## [GetConfiguration( )](method_GetConfiguration)
[`%configuation = $index->GetConfiguration( );`](method_GetConfiguration)\
Returns the running configuration of the Geo::Index object.

## [GetStatistics( )](method_GetStatistics)
[`@stats = $index->GetStatistics( );`](method_GetStatistics)\
Returns statistics regarding the Geo::Index object.
