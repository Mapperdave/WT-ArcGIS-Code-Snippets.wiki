This ArcGIS Arcade expression is used to generate an Asset ID for a feature in a dataset. The expression checks the type of edit being performed on the feature (insert, update, delete, or not applicable) and takes different actions based on the edit type.

In the case of an insert edit, the expression first retrieves a FeatureSetbyName() of all features in a layer named "Service Territory", and includes all attributes. It then uses the Intersects() function to find the Sewershed feature that intersects with the current feature being edited.

The matched Sewershed feature is then used to retrieve its Asset ID Prefix attribute, which is used to generate the Asset ID for the current feature. The Asset ID is composed of a prefix, a Sewershed prefix, and an index. The the prefix is a fixed string ("MH-"), the index is a number that is incremented for each new feature in the zone, and Sewershed prefix is the Asset ID Prefix attribute of the matched zone.

To calculate the index for the current feature, the expression retrieves the full set of features in the dataset and filters it to include only those that intersect with the matched zone feature. It then counts the number of features in the zone and increments it by 1 to get the index for the current feature.

In the case of an update or delete edit, the expression simply returns the Asset ID of the current feature without modifying it. In the case of a not applicable edit type, the expression also returns the Asset ID of the current feature without modifying it. Here is an example using the Manholes sewer layer:


    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
        //PREFIX INFO
    var zones = FeatureSetByName($datastore,"Service Territory",["*"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)
    var prefix = IIF(IsEmpty(matchedZone), null, matchedZone.AssetIDPrefix);
    
    //INDEX INFO
    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)
    var countpoints = Count(featuresinshed)
    var index = Sum((countpoints)+1)
    
    //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","MH-" + prefix + "-" + index)
        
    } else if ($editContext.editType == "UPDATE") {
        //code if the edit is an update
        return $feature.assetid
    } else if ($editContext.editType == "DELETE") {
        //code if the edit is a delete 
            return $feature.assetid
    } else if ($editContext.editType == "NA") {
        //code when edit type is not applicable, for example batch calculation or validation rules
            return $feature.assetid
    }