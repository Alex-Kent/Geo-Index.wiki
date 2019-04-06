Click on any method name for more details.

# Indexing

## [new(…)](new(...))
[`$index = Geo::Index->new()`;](new(...))\
Create a new empty index using default options:\
Radius and circumferences are those of Earth, `levels` is set to 20 (~40 m index resolution).

[`$index = Geo::Index->new( \@points );`](new(...))\
Create a new index using default options and populate it with the given points.

[`$index = Geo::Index->new( \%options );`](new(...))\
Create a new empty index using specified options.

[`$index = Geo::Index->new( \@points, \%options );`](new(...))\
Create a new index using specified options and populate it with the given points.

## [IndexPoints(…)](IndexPoints(...))
[`$index->IndexPoints( \@points );`](IndexPoints(...))\
Add points in list to the index

## [Index(…)](Index(...))
[`$index->Index( \%point );`](Index(...))\
[`$index->Index( \@point );`](Index(...))\
Add a single point to the index

## [DeletePointIndex(…)](DeletePointIndex(...))
[`$index->DeletePointIndex( \%point );`](DeletePointIndex(...))\
Delete specified point from index

# Searching

## [Search(…)](Search(...))
[`@results     = $index->Search( \%point, \%options );`](Search(...))\
[`$results_ref = $index->Search( \%point, \%options );`](Search(...))\
Search index for points near a given point

## [SearchByBounds(…)](SearchByBounds(...))
[`@results = $index->SearchByBounds( \@bounds, \%options );`](SearchByBounds(...))\
[`@results = $index->SearchByBounds( \%bounds, \%options );`](SearchByBounds(...))\
[`$results = $index->SearchByBounds( \@bounds, \%options );`](SearchByBounds(...))\
[`$results = $index->SearchByBounds( \%bounds, \%options );`](SearchByBounds(...))\
Search index for points within a given bounding box

## [Closest(…)](Closest(...))
[`@results = $index->Closest( \%point );`](Closest(...))\
[`$results = $index->Closest( \%point );`](Closest(...))\
[`@results = $index->Closest( \%point, \%options );`](Closest(...))\
[`$results = $index->Closest( \%point, \%options );`](Closest(...))\
[`@results = $index->Closest( \%point, $number_of_points_desired );`](Closest(...))\
[`$results = $index->Closest( \%point, $number_of_points_desired );`](Closest(...))\
[`@results = $index->Closest( \%point, $number_of_points_desired, \%options );`](Closest(...))\
[`$results = $index->Closest( \%point, $number_of_points_desired, \%options );`](Closest(...))\
Find the point or points closest to a given point

## [Farthest(…)](Farthest(...))
[`@results = $index->Farthest( \%point );`](Farthest(...))\
[`$results = $index->Farthest( \%point );`](Farthest(...))\
[`@results = $index->Farthest( \%point, \%options );`](Farthest(...))\
[`$results = $index->Farthest( \%point, \%options );`](Farthest(...))\
[`@results = $index->Farthest( \%point, $number_of_points_desired );`](Farthest(...))\
[`$results = $index->Farthest( \%point, $number_of_points_desired );`](Farthest(...))\
[`@results = $index->Farthest( \%point, $number_of_points_desired, \%options );`](Farthest(...))\
[`$results = $index->Farthest( \%point, $number_of_points_desired, \%options );`](Farthest(...))\
Find the point or points farthest from a given point

## [AllPoints( )](AllPoints(%20))
[`@all_points = $index->AllPoints( );`](AllPoints(%20))\
[`$all_points = $index->AllPoints( );`](AllPoints(%20))\
Returns all points currently in index

# Distance and measurement

## [Distance(…)](Distance(...))
[`$meters = $index->Distance( \%point_1, \%point_2 );`](Distance(...))\
[`$meters = $index->Distance( \@point_1, \@point_2 );`](Distance(...))\
[`$meters = $index->Distance( \%point_1, \@point_2 );`](Distance(...))\
[`$meters = $index->Distance( \@point_1, \%point_2 );`](Distance(...))\
Returns the distance in meters between two points

## [DistanceFrom(…)](DistanceFrom(...))
[`$meters = $index->DistanceFrom( \%point_1 );`](DistanceFrom(...))\
[`$meters = $index->DistanceFrom( \@point_1 );`](DistanceFrom(...))\
Set an initial point to measure distances from

## [DistanceTo(…)](DistanceTo(...))
[`$meters = $index->DistanceTo( \%point_2 );`](DistanceTo(...))\
[`$meters = $index->DistanceTo( \@point_2 );`](DistanceTo(...))\
Returns the distance in meters between the specified point and the one set 
earlier with [`DistanceFrom(...)`](method_DistanceFrom).

## [OneDegreeInMeters(…)](OneDegreeInMeters(...))
[`( $meters_ns, $meters_ew ) = $index->OneDegreeInMeters( $latitude_radians );`](OneDegreeInMeters(...))\
Returns length in meters of one degree (N/S and E/W) at given latitude

## [OneMeterInDegrees(…)](OneMeterInDegrees(...))
[`( $degrees_ns, $degrees_ew ) = $index->OneMeterInDegrees( $latitude_radians );`](OneMeterInDegrees(...))\
Returns length in degrees of one meter (N/S and E/W) at given latitude

# Metadata

## [GetConfiguration( )](GetConfiguration(%20))
[`%configuation = $index->GetConfiguration( );`](GetConfiguration(%20))\
Returns the running configuration of the Geo::Index object.

## [GetStatistics( )](GetStatistics(%20))
[`@stats = $index->GetStatistics( );`](GetStatistics(%20))\
Returns statistics regarding the Geo::Index object.

# Miscellaneous

## [Sweep(…)](Sweep(...))
[`$index->Sweep( );`](Sweep(...))\
[`$index->Sweep( \%point );`](Sweep(...))\
[`$index->Sweep( \@points );`](Sweep(...))\
Remove data generated by searches from some or all points

## [Vacuum(…)](Vacuum(...))
[`$index->Vacuum( );`](Vacuum(...))\
[`$index->Vacuum( \%point );`](Vacuum(...))\
[`$index->Vacuum( \@points );`](Vacuum(...))\
Remove all data generated by Geo::Index from some or all points

## [PointCount( )](PointCount(%20))
[`$count = $index->PointCount( );`](PointCount(%20))\
Returns the number of points currently in index