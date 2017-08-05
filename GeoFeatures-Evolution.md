### Remove LinearRing in favor of closed LineString?

LinearRing is nothing more than a LineString which is closed.  LinearRing is also nearly an exact copy of LineString accept that LinearRing is not only a Curve but also a Surface so the area can be calculated from it.  This entry is to consider removing LinearRing in favor of LineString.  

Pros:
- Removes a lot of redundancy in the code line. 

Cons:
- Polygon will have to change to use a LineString instead of LinearRings


### Validate on construction or have isValid()?

Currently we have no way of checking whether the object conforms to the constraints of a geometry of its type.  For instance a LinearRing must be closed, simple, and have 0 or 3 or more coordinates.

Things I've considered:

- Validating on construction
- Implementing an isValid() method to test for the above criteria.

Currently, we have implemented modifiable structures so the validation at construction strategy will force us to make these non-modifiable in order to maintain the state of the object.  

### Nothing

Currently the issue of "Nothingness" must be figured out.  Do we support empty points, etc.

We originally built GeoFeatures 2 on the concept that a coordinate/point could not be empty.  It does not seem to make much sense to me but it also can be useful in certain situations.  There is also inconsistent support in various specifications for this.  For instance, WKT defines POINT EMPTY where as WKB has not representation for the same. (edited)

There is also the idea of having a GEOMETRYCOLLECTION ( POINT EMPTY, LINESTRING EMPTY).  How would we represent and convert this between different formats?

Here is the current state of support for and Empty Point type in various specifications and implementations.

Empty Point Support
* WKT     : POINT EMPTY
* WKB     : Does NOT Support
* GeoJSON : Does NOT Support
* Boost   : POINT() or POINT EMPTY will result in a point with zeros for values.  
* JTS     : Uses special version of WKT with no support for POINT EMPTY but does seem to support the creation of an empty point by allowing you to create a point with a null coordinate.

There has been a lot of discussion of this over time and here are various links to opinions for and against the Empty Point.

- http://lists.osgeo.org/pipermail/postgis-users/2003-April/002346.html
- http://lists.geojson.org/pipermail/geojson-geojson.org/2011-June/000559.html
- http://boost-geometry.203548.n3.nabble.com/WKT-empty-td207793.html
- http://www.geopackage.org/spec/ - Search "encoding for an empty point set"
- http://gis.stackexchange.com/questions/109889/wkt-what-is-the-reasoning-behind-the-concept-of-a-point-empty
- http://gis.stackexchange.com/questions/106932/empty-geometries-in-geometrycollection
- https://github.com/Toblerity/Shapely/issues/77

If we defined that then you would be able to do all kinds of silly things like:
```
MultiPoint( Point(NaN, NaN), Point(NaN, NaN), Point(NaN, NaN), Point(NaN, NaN) )
```
Is that an Empty MultiPoint or a MultiPoint with 4 Empty Points or something else entirely?
```
GeometryCollection( MultiPoint( Point(NaN, NaN), Point(NaN, NaN), Point(NaN, NaN), Point(NaN, NaN) ) )
```

### Operation return types

I’m seeing a lot variation between the other geometry libraries on return types for set operations like intersection and union.  For instance, in boost, a LineString.intersection(MultiLineString) will always return a MultiLIneString even if there is only 1 LineString in the multi (e.g. `MULTILINESTRING((2 0,4 0))`. JTS, on the other hand, will return a LineString in the same intersection (e.g. `LINESTRING(2 0,4 0)` given the same inputs).  I believe boost may have been forced into returning what they did because of the high static nature of the library.

We’ll need to make a choice on this and I’m leaning toward returning a single type object if there is only one to return (like JTS).  The existing GeoFeatures returns the single as well converting boosts output to the single if it finds only one in the returned collection type.
### Tuple as first class Coordinate

With the introduction of Swift 3 there is the possibility that they will allow Tuple types to be extended and implement protocols.  This opens up the doors to make the Tuple type our coordinates in the system.

### Geometry is not constrained to Coordinate type

### GoemetryCollection constrained to Coordinate type

Should `GeometryCollection` be constrained to a CoordinateType like all the rest of the library?

So we’d get this:
```   
public struct GeometryCollection<CoordinateType : protocol<Coordinate, CopyConstructable>> : Geometry {}
```

Currently, we have an unconstrained `GeometryCollection` so it can contain a `Point<Coordinate2D>` along with a `Point<Coordinate3DM>` in the same collections.  None of the other collection types allow that.

The question at hand is really about the design of the `GeometryCollection` struct itself.  If we come out with the `GeometryCollection` like it is now and then change it later to require specialization (i.e. `GeometryCollection<CoordinateType>`) we’ll possibly force a lot of changes on the users.  I'd like to make sure we have the correct overall design of GeoFeatures on initial launch.  Currently all types accept for `GeometryCollection` are constrained to a particular` CoordinateType` on instantiation. For Instance:
```
Point<Coordinate2D>(coordinate: (1,1))
Polygon<Coordinate2D>(rings: ([(0,0), (0,7), (4,2), (2,0), (0,0)],[]))
LineString<Coordinate3D>(elements:[(0,0,0), (0,7,0), (4,2,0), (2,0,0), (0,0,0)])
MultiPoint<Coordinate2D>(elements: [Point(coordinate: (x: 1.001, y: 1.001)),Point(coordinate: (x: 2.002, y: 2.002))]))
```
And then we have `GeometryCollection`:
```
GeometryCollection(elements:  [ Point<Coordinate2D>(coordinate: (x: 1.0, y: 1.0)),  LineString<Coordinate3D>(elements: [(x: 1.0, y: 1.0, z: 1.0), (x: 2.0, y: 2.0, z: 2.0 ), (x: 3.0, y: 3.0, z: 3.0)]))
```
Notice it can hold a combination of Geometries with different `CoordinateType`s.  Adding a generic constraint to `GeometryCollection` would force all Geometries added to the collection to have the same `CoordinateType`.

### Casting of a struct (ThreeDimensional, Measured)

We need to figure out how to handle 3D and measured

### Do we support 3D math?
My current thoughts on this is NO, we do not support 3D math.

### Do we support Measured?
Yes, in some methods we do support Measured so that distance to locations can be calculated.

