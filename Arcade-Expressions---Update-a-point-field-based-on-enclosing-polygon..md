To update an attribute field for a point with an attribute of the enclosing polygon in Arcade, you can use the Intersects() function to find the polygon that the point intersects with, and then use the Attribute() function to retrieve the value of the desired attribute from the polygon. Here is an example expression:


    var poly = Intersects(polygon_layer, point);
    var attr = Attribute(polygon_layer, poly, "attribute_name");
    return attr;

In this expression, polygon_layer is the layer that contains the polygons, point is the point feature for which you want to update the attribute, and attribute_name is the name of the attribute that you want to retrieve from the polygon.

You can then use this expression as the value for the attribute field in the point layer. When the expression is evaluated for each point feature, it will find the polygon that the point intersects with, and return the value of the specified attribute from the polygon.