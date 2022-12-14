To update an attribute field for a point with an attribute of the enclosing polygon in Arcade, you can use the Intersects() function to find the polygon that the point intersects with, and then use the First() function to retrieve the value of the desired attribute from the polygon. Here is an example expression:

    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["AssetIDPrefix"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    return IIF(IsEmpty(matchedZone), null, matchedZone.AssetIDPrefix);

    } else if ($editContext.editType == "UPDATE") {
        //code if the edit is an update
        return $feature.sewershedprefix
    } else if ($editContext.editType == "DELETE") {
        //code if the edit is a delete 
          return $feature.sewershedprefix
    } else if ($editContext.editType == "NA") {
        //code when edit type is not applicable, for example batch calculation or validation rules
          return $feature.sewershedprefix
    }

In this expression, "Service Territory" is the layer that contains the polygons, $feature is the point feature for which you want to update the attribute, and matchedZone.AssetIDPrefix is the name of the attribute that you want to retrieve from the polygon.

You can then use this expression as the value for the attribute field in the point layer. When the expression is evaluated for each point feature, it will find the polygon that the point intersects with, and return the value of the specified attribute from the polygon.