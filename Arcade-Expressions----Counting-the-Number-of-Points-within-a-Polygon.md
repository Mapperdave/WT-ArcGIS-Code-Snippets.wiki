To count how many points are enclosed in a polygon in Arcade, you can use the Count() function in combination with the Getfeatureset() function. The Getfeatureset() function can be used to select only the points that are contained within the polygon, and the Count() function can be used to count the number of points that are returned by the Getfeatureset() function. Here is an example expression:


    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
        var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)
    
    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countpoints = Count(featuresinshed)

    return Sum((countpoints)+1)

    } else if ($editContext.editType == "UPDATE") {
        //code if the edit is an update
    return $feature.idindex
    } else if ($editContext.editType == "DELETE") {
    //code if the edit is a delete 
    return $feature.idindex
    } else if ($editContext.editType == "NA") {
    ``//code when edit type is not applicable, for example batch calculation or validation rules
    return $feature.idindex
    }

In this expression, point_layer is the layer that contains the points, polygon is the polygon feature that you want to count the points within, and $feature is a reference to the current feature being evaluated (i.e. the polygon).

When the expression is evaluated for each polygon feature, it will select only the points that intersect the polygon, and then return the count of those points. This will give you the number of points that are contained within each polygon.