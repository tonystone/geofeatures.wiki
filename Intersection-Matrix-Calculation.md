This relates to the calculation of the DE-9IM matrix (Dimensionally Extended nine-Intersection Model), so we need to know the dimensions of various geometries.

A 9 intersection matrix is of the form:  
     
      |   I   |   B   |   E    
    I | I ∩ I | I ∩ B | I ∩ E    
    B | B ∩ I | B ∩ B | B ∩ E    
    E | E ∩ I | E ∩ B | E ∩ E   

I - Interior  
B - Border  
E - Exterior  


**The dimension of the empty set is .false.**

Calculation is immediate. 


**The dimension of the intersection of two geometries, at least one of which is the empty set, is .false.**

Calculation is immediate.


**The dimension of the intersection of two geometries, at least one of which is dimension .zero, is .zero or .false**

The interior of a point or multipoint is the point or points themselves.
The boundary of a point or multipoint is empty.

To determine if two geometries of dimension .zero intersect, create an array that combines both array of points.  Call this the original array.  From that array create a set and then a new array.  Compare the size of this new array to the original.  If they differ, they intersect, else they do not.  If they do intersect, the dimension is .zero, else .false.

The IM for the two disjoint geometries of dimension .zero is FF0FFF0F2.  The IM for two dimension .zero geometries intersecting at a set of points is either 0F0FFF0F2, if neither geometry is a subset of the other, 0FFFFF0F2, if the first geometry is a proper subset of the second, 0F0FFFFF2, if the second geometry is a proper subset of the first, and FFFFFFFF2, if the two sets of points are identical.

**The dimension of the intersection of two geometries, one of which is dimension .one and the other dimension .zero, is either .zero or .false**

To determine if two geometries, one of size .one and the other of size .zero, intersect, each point must be checked to see if it lies on any of the line segments for the geometry of size .one.  As soon as a point is found that does lie on a line segment, return a dimension of .zero, else return a dimension of .false.

The IM for the two disjoint geometries of dimensions .one and .zero, in that order, is FF1FF00F2.  
The IM for a LineString (not a LinearRing) and a geometry of dimension .zero, in that order, is  
I ∩ I = 0, if a point intersects the interior of the LineString, else .false  
I ∩ B = .false  
I ∩ E = 1  
B ∩ I = 0, if a point intersects an endpoint of the LineString, else .false  
B ∩ B = .false  
B ∩ E = 0, if in the set of points at least one point is not an endpoint of the LineString, else .false  
E ∩ I = 0, if at least one point does not lie on the LineString, else .false  
E ∩ B = .false  
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

The IM for a LinearRing and a geometry of dimension .zero, in that order, is  
I ∩ I = 0, if a point intersects the LinearRing, else .false  
I ∩ B = .false  
I ∩ E = 1  
B ∩ I = .false  
B ∩ B = .false  
B ∩ E = .false  
E ∩ I = 0, if at least one point does not lie on the LinearRing, else .false  
E ∩ B = .false  
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.
 
The boundary of a MultilineString is those points that are in the boundaries of an odd number of its elements (curves).
The interior of a MultilineString is those points that are left when the boundary points are removed.
The IM for a MultilineString and a geometry of dimension .zero, in that order, is  
I ∩ I = 0, if a point intersects the interior of the MultilineString, else .false  
I ∩ B = .false  
I ∩ E = 1  
B ∩ I = 0, if a point intersects the boundary of the MultilineString, else .false  
B ∩ B = .false  
B ∩ E = 0, if in the set of points at least one point is not part of the boundary of the MultilineString, else .false  
E ∩ I = 0, if at least one point does not lie on the MultilineString, else .false  
E ∩ B = .false  
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

To determine if two geometries, one of size .two and the other of size .zero, intersect, each point must be checked to see if it inside or on the boundary of each polygon, making sure to check if it is inside a hole within the polygon.  If a single point is inside a polygon, not a hole, return .zero, else return .false.

The IM for the two disjoint geometries of dimensions .two and .zero, in that order, is FF2FF10F2.  
The IM for a Polygon and a geometry of dimension .zero, in that order, is  
I ∩ I = 0, if a point intersects the interior of the Polygon, else .false  
I ∩ B = .false  
I ∩ E = 2  
B ∩ I = 0, if a point intersects the Polygon boundary, else .false  
B ∩ B = .false  
B ∩ E = 1  
E ∩ I = 0, if at least one point lies outside the Polygon, else .false  
E ∩ B = .false  
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

The IM for a MultiPolygon and a geometry of dimension .zero, in that order, is  
I ∩ I = 0, if a point intersects the interior of the MultiPolygon, else .false  
I ∩ B = .false  
I ∩ E = 2  
B ∩ I = 0, if a point intersects the MultiPolygon boundary, else .false  
B ∩ B = .false  
B ∩ E = 1  
E ∩ I = 0, if at least one point lies outside the MultiPolygon, else .false  
E ∩ B = .false  
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

**The dimension of the intersection of two geometries, both of which are dimension .one, is either .zero, .one, or .false**

Use the SweepLineIntersector algorithm.  If two segments overlap on any sub-segment, return .one, if they intersect at one more points, return .zero, else return .false.

The IM for the two disjoint geometries of dimension .one is (1) FF1FF0102, if both geometries are not LinearRings, or (2) FF1FFF102, if the first geometry is a LinearRing, (3) FF1FF01F2, if the second geometry is a LinearRing, or (4) FF1FFF1F2, if both geometries are LinearRings.

The IM for two LineStrings (not LinearRings) is  
I ∩ I = 0, if two line segments intersect at the interior of both LineStrings, else .false  
I ∩ B = 0, if the interior of one line segment intersects an endpoint of another line segment, else .false  
I ∩ E = 1, if part of one line segment of the first LineString lies outside of the second LineString, else .false (Note this value cannot be 0.)  
B ∩ I = 0, if the interior of one line segment intersects an endpoint of another line segment, else .false    
B ∩ B = 0, if the endpoints of the LineStrings meet at one more points, else .false   
B ∩ E = 0, if the two endpoints of the first LineString do not both lie on the second LineString, else .false    
E ∩ I = 1, if part of one line segment of the second LineString lies outside of the first LineString, else .false (Note this value cannot be 0.)    
E ∩ B = 0, if the two endpoints of the second LineString do not both lie on the first LineString, else .false     
E ∩ E = 2  

The IM for a LineString (not LinearRing) and a LinearRing, in that order, is  
I ∩ I = 0, if line segments from each geometry intersect at the interior of both, else .false  
I ∩ B = 0, .false  
I ∩ E = 1, if part of one line segment of the LineString lies outside of the LinearRing, else .false (Note this value cannot be 0.)  
B ∩ I = 0, if at least one of the endpoints of the LineString intersects the LinearRing, else .false    
B ∩ B = .false   
B ∩ E = 0, if the two endpoints of the LineString do not both lie on the LinearRing, else .false    
E ∩ I = 1 (Note part of the LinearRing must lie outside of the LineString)    
E ∩ B = .false     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above. 

The IM for a MultilineString (not LinearRing?) and a LineString, in that order, is  
I ∩ I = 0, if line segments from each geometry intersect at the interior of both, else .false  
I ∩ B = 0, if the interior of one line segment of the MultilineString intersects an endpoint of the LineString, else .false  
I ∩ E = 1, if part of one line segment of the MultilineString lies outside of the LineString, else .false (Note this value cannot be 0.)  
B ∩ I = 0, if at least one of the endpoints of the MultilineString intersects the interior of the LineString, else .false    
B ∩ B = 0, if at least one of the endpoints of the MultilineString intersects one of the endpoints of the LineString, else .false   
B ∩ E = 0, if at least one of the endpoints of the MultilineString does not lie on the LineString, else .false    
E ∩ I = 1, if part of the LineString lies outside of the MultilineString, else .false (Note this value cannot be 0.)  
E ∩ B = 0, if the two endpoints of the LineString do not lie on the MultilineString, else .false      
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

The IM for a MultilineString (not LinearRing?) and a LinearRing, in that order, is  
I ∩ I = 0, if line segments from each geometry intersect at the interior of both, else .false  
I ∩ B = .false  
I ∩ E = 1, if part of one line segment of the MultilineString lies outside of the LinearRing, else .false (Note this value cannot be 0.)  
B ∩ I = 0, if at least one of the endpoints of the MultilineString intersects the LinearRing, else .false    
B ∩ B = .false   
B ∩ E = 0, if at least one of the endpoints of the MultilineString does not lie on the LinearRing, else .false    
E ∩ I = 1, if part of the LinearRing lies outside of the MultilineString, else .false (Note this value cannot be 0.)  
E ∩ B = .false      
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

The IM for two MultilineStrings (not LinearRings?) is  
I ∩ I = 0, if line segments from each geometry intersect at the interior of both, else .false  
I ∩ B = 0, if the interior of one line segment of the first MultilineString intersects an endpoint of the second MultilineString, else .false  
I ∩ E = 1, if part of one line segment of the first MultilineString lies outside of the second MultilineString, else .false (Note this value cannot be 0.)  
B ∩ I = 0, if at least one of the endpoints of the first MultilineString intersects the interior of the second MultilineString, else .false    
B ∩ B = 0, if at least one of the endpoints of the first MultilineString intersects one of the endpoints of the second MultilineString, else .false   
B ∩ E = 0, if at least one of the endpoints of the first MultilineString does not lie on the second MultilineString, else .false    
E ∩ I = 1, if part of the second MultilineString lies outside of the first MultilineString, else .false (Note this value cannot be 0.)  
E ∩ B = 0, if at least of the endpoints of the second MultilineString do not lie on the first MultilineString, else .false      
E ∩ E = 2   

**The dimension of the intersection of two geometries, one of which is dimension .one and the other dimension .two, is either .zero, .one, or .false**

Use the SweepLineIntersector algorithm.  If two segments, one from each geometry, overlap on any sub-segment, return .one.  If a segment from the one-dimensional geometry crosses into the interior of the polygon, return .one.  If the one-dimensional geometry is completely contained in the polygon, but not completely contained in one of its holes, return .one.  If the one-dimensional geometry is completely contained in a hole of the polygon, return .zero.  If the two geometries intersect at one more points, return .zero, else return .false. 

The IM for the two disjoint geometries of dimensions .two and .one, in that order, is (1) FF2FF1102, if the second geometry is a LineString or MultilineString, or (2) FF2FF11F2, if the second geometry is a LinearRing. If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.  

The IM for a Polygon and a LineString (not LinearRing), in that order, that do intersect is  
I ∩ I = 1, if at least one line segment of the LineString enters the interior of the Polygon, else .false (Note this value cannot be 0.)  
I ∩ B = 0, if the interior of one line segment of the LineString is inside the Polygon, else .false  
I ∩ E = 2  
B ∩ I = 1, if one line segment of the boundary of the Polygon overlaps one line segment from the LineString, else 0, if the interior of the LineString touches the Polygon at most at a set of points, else .false    
B ∩ B = 0, if the endpoints of the LineString touch the line segments of the boundary of the Polygon at one or more points, else .false   
B ∩ E = 1    
E ∩ I = 1, if part of one line segment of the LineString lies outside of the Polygon, else .false (Note this value cannot be 0.)    
E ∩ B = 0, if at least one endpoint of the LineString lies outside of the Polygon, else .false     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.  

The IM for a Polygon and a LinearRing, in that order, that do intersect is  
I ∩ I = 1, if at least one line segment of the LinearRing enters the interior of the Polygon, else .false (Note this value cannot be 0.)  
I ∩ B = .false  
I ∩ E = 2  
B ∩ I = 1, if one line segment of the boundary of the Polygon overlaps one line segment from the LinearRing, else 0, if the interior of the LinearRing touches the Polygon at most at a set of points, else .false    
B ∩ B = .false   
B ∩ E = 1, if the boundary of the Polygon is not the same as the LinearRing, else .false (Note this value cannot be 0.)  
E ∩ I = 1, if part of one line segment of the LinearRing lies outside of the Polygon, else .false (Note this value cannot be 0.)    
E ∩ B = .false     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.  

The IM for a Polygon and a MultilineString (not LinearRing), in that order, that do intersect is  
I ∩ I = 1, if at least one line segment of the MultilineString enters the interior of the Polygon, else .false (Note this value cannot be 0.)  
I ∩ B = 0, if the interior of one line segment of the MultilineString is inside the polygon, else .false  
I ∩ E = 2  
B ∩ I = 1, if one line segment of the boundary of the Polygon overlaps one line segment from the MultilineString, else 0, if the interior of the MultilineString touches the Polygon at most at a set of points, else .false    
B ∩ B = 0, if the endpoints of the MultilineString touch the line segments of the boundary of the Polygon at one or more points, else .false   
B ∩ E = 1    
E ∩ I = 1, if part of one line segment of the MultilineString lies outside of the Polygon, else .false (Note this value cannot be 0.)    
E ∩ B = 0, if at least one endpoint of the MultilineString lies outside of the Polygon, else .false     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.  

The IM for a MultiPolygon and a LineString (not LinearRing), in that order, that do intersect is  
I ∩ I = 1, if at least one line segment of the LineString enters the interior of the MultiPolygon, else .false (Note this value cannot be 0.)  
I ∩ B = 0, if the interior of one line segment of the LineString is inside the MultiPolygon, else .false  
I ∩ E = 2  
B ∩ I = 1, if one line segment of the boundary of the MultiPolygon overlaps one line segment from the LineString, else 0, if the interior of the LineString touches the MultiPolygon at most at a set of points, else .false    
B ∩ B = 0, if the endpoints of the LineString touch the line segments of the boundary of the MultiPolygon at one or more points, else .false   
B ∩ E = 1    
E ∩ I = 1, if part of one line segment of the LineString lies outside of the MultiPolygon, else .false (Note this value cannot be 0.)    
E ∩ B = 0, if at least one endpoint of the LineString lies outside of the MultiPolygon, else .false     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

The IM for a MultiPolygon and a LinearRing, in that order, that do intersect is  
I ∩ I = 1, if at least one line segment of the LinearRing enters the interior of the MultiPolygon, else .false (Note this value cannot be 0.)  
I ∩ B = .false  
I ∩ E = 2  
B ∩ I = 1, if one line segment of the boundary of the MultiPolygon overlaps one line segment from the LinearRing, else 0, if the interior of the LinearRing touches the MultiPolygon at most at a set of points, else .false    
B ∩ B = .false   
B ∩ E = 1, if the boundary of the MultiPolygon does not completely contain the LinearRing, else .false (Note this value cannot be 0.)  
E ∩ I = 1, if part of one line segment of the LinearRing lies outside of the MultiPolygon, else .false (Note this value cannot be 0.)    
E ∩ B = .false     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.  

The IM for a MultiPolygon and a MultilineString (not LinearRing), in that order, that do intersect is  
I ∩ I = 1, if at least one line segment of the MultilineString enters the interior of the MultiPolygon, else .false (Note this value cannot be 0.)  
I ∩ B = 0, if the interior of one line segment of the MultilineString is inside the MultiPolygon, else .false  
I ∩ E = 2  
B ∩ I = 1, if one line segment of the boundary of the MultiPolygon overlaps one line segment from the MultilineString, else 0, if the interior of the MultilineString touches the MultiPolygon at most at a set of points, else .false    
B ∩ B = 0, if the endpoints of the MultilineString touch the line segments of the boundary of the MultiPolygon  at one or more points, else .false   
B ∩ E = 1    
E ∩ I = 1, if part of one line segment of the MultilineString lies outside of the MultiPolygon, else .false (Note this value cannot be 0.)    
E ∩ B = 0, if at least one endpoint of the MultilineString lies outside of the MultiPolygon, else .false     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.  

**The dimension of the intersection of two geometries, both of which are dimension .two, is either .zero,.one, .two., or .false**

If a line segment from one polygon boundary crosses over a line segment of the boundary of the other polygon, then return .two.  If one polygon is completely contained inside another polygon, but not completely contained inside a hole within the first polygon, return .two.  If the boundaries of the two polygons overlap perfectly, return .two. If the boundaries of the two polygons overlap on any sub-segment, return .one.  If the boundaries of the two polygons touch at one or more points, return .zero, else return .false.

The IM for the two disjoint geometries of dimensions .two is FF2FF1212.

The IM for two Polygons that do intersect is  
I ∩ I = 2, if the interiors overlap, else .false (Note this value cannot be 1 or 0.)  
I ∩ B = 1, if the interior of one line segment of one Polygon is inside the second Polygon, else .false  (Note this value cannot be 0.)  
I ∩ E = 2, if the first Polygon is not a subset of the second Polygon, .else .false.  (Note this value cannot be 1 or 0.)    
B ∩ I = 1, if one line segment of the boundary of the first Polygon is inside the second Polygon, else .false  (Note this value cannot be 0.)    
B ∩ B = 1, if line segments from each Polygon overlap, else 0, if the boundaries of the Polygons touch at one or more points, else .false   
B ∩ E = 1, if the first Polygon is not a subset of the second Polygon, else .false (Note this value cannot be 0.)     
E ∩ I = 2, if the second Polygon is not a subset of the first Polygon, .else .false.  (Note this value cannot be 1 or 0.)    
E ∩ B = 1, if the second Polygon is not a subset of the first Polygon, else .false (Note this value cannot be 0.)     
E ∩ E = 2  

The IM for a MultiPolygon and a Polygon, in that order, that do intersect is  
I ∩ I = 2, if the interiors overlap, else .false (Note this value cannot be 1 or 0.)  
I ∩ B = 1, if the interior of one line segment of the Polygon is inside the MultiPolygon, else .false  (Note this value cannot be 0.)  
I ∩ E = 2, if the MultiPolygon is not a subset of the Polygon, .else .false.  (Note this value cannot be 1 or 0.)    
B ∩ I = 1, if one line segment of the boundary of the MultiPolygon is inside the Polygon, else .false  (Note this value cannot be 0.)    
B ∩ B = 1, if line segments from the MultiPolygon and Polygon overlap, else 0, if the boundaries of the MultiPolygon and Polygon touch at one or more points, else .false   
B ∩ E = 1, if the MultiPolygon is not a subset of the Polygon, else .false (Note this value cannot be 0.)     
E ∩ I = 2, if the Polygon is not a subset of the MultiPolygon, .else .false.  (Note this value cannot be 1 or 0.)    
E ∩ B = 1, if the Polygon is not a subset of the MultiPolygon, else .false (Note this value cannot be 0.)     
E ∩ E = 2  
If the order of the two geometries is reversed, the intersection matrix would be the transpose of the above.

The IM for two MultiPolygons that do intersect is  
I ∩ I = 2, if the interiors overlap, else .false (Note this value cannot be 1 or 0.)  
I ∩ B = 1, if one line segment of the second MultiPolygon is inside the first MultiPolygon, else .false  (Note this value cannot be 0.)  
I ∩ E = 2, if the first MultiPolygon is not a subset of the second MultiPolygon, .else .false.  (Note this value cannot be 1 or 0.)    
B ∩ I = 1, if one line segment of the boundary of the first MultiPolygon is inside the second MultiPolygon, else .false  (Note this value cannot be 0.)    
B ∩ B = 1, if line segments from the two MultiPolygons overlap, else 0, if the boundaries of the MultiPolygons touch at one or more points, else .false   
B ∩ E = 1, if the first MultiPolygon is not a subset of the second MultiPolygon, else .false (Note this value cannot be 0.)     
E ∩ I = 2, if the second MultiPolygon is not a subset of the first MultiPolygon, .else .false.  (Note this value cannot be 1 or 0.)    
E ∩ B = 1, if the second MultiPolygon is not a subset of the first MultiPolygon, else .false (Note this value cannot be 0.)     
E ∩ E = 2  

Next steps:
- We have to know what types of geometries are allowed and whether we can assume the geometries are valid.  
- Have a mechanism to calculate the intersection of geometries of dimension .zero with all other geometries  
- Return an indicator as to whether that intersection is on a boundary point or an interior point or none.  (Note that a geometry of dimension .zero not intersecting with the boundary or interior of another geometry necessarily implies that it does intersect with the exterior of that geometry.)  Return the set of intersection points as well.  
- Set up tests to calculate the intersection matrices of any geometry with a geometry of dimension zero.  Make sure that if the order of the two geometries are reversed that the intersection matrices are transposes of each other.  