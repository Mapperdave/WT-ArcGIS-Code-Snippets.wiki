To count how many points are enclosed in a polygon in Arcade, you can use the Count() function in combination with the Filter() function. The Filter() function can be used to select only the points that are contained within the polygon, and the Count() function can be used to count the number of points that are returned by the Filter() function. Here is an example expression:


    var points = Filter(point_layer, Intersects(polygon, $feature));
    return Count(points);

In this expression, point_layer is the layer that contains the points, polygon is the polygon feature that you want to count the points within, and $feature is a reference to the current feature being evaluated (i.e. the polygon).

When the expression is evaluated for each polygon feature, it will select only the points that intersect the polygon, and then return the count of those points. This will give you the number of points that are contained within each polygon.