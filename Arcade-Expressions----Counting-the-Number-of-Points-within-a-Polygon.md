This ArcGIS Arcade expression is used to generate an ID Index for a feature in a dataset. The expression checks the type of edit being performed on the feature (insert, update, delete, or not applicable) and takes different actions based on the edit type.

In the case of an insert edit, the expression retrieves the full set of features in the dataset and filters it to include only those that intersect with the matched zone feature. It then counts the number of features in the zone and increments it by 1 to get the index for the current feature.

In the case of an update or delete edit, the expression simply returns the ID Index of the current feature without modifying it. In the case of a not applicable edit type, the expression also returns the ID Index of the current feature without modifying it. Here is an example expression:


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
    //code when edit type is not applicable, for example batch calculation or validation rules
    return $feature.idindex
    }
