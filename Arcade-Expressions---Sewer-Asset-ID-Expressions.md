# Manholes
## Manholes-Sewershed-Prefix
### Code Snippet:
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
## Manhole-IDindex
### Code Snippet:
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
## Manhole-AssetID
### Code Snippet:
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

# Service Connection
## Service Connection-Sewershed-Prefix
### Code Snippet:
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
## Service Connection-IDindex
### Code Snippet:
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
## Service Connection-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","CON-" + prefix + "-" + index)
    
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

# Pump
## Pump-Sewershed-Prefix
### Code Snippet:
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
## Pump-IDindex
### Code Snippet:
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
## Pump-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","PS-" + prefix + "-" + index)
    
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

# Sewer Lift Station
## Sewer Lift Station-Sewershed-Prefix
### Code Snippet:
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
## Sewer Lift Station-IDindex
### Code Snippet:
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
## Sewer Lift Station-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","LS-" + prefix + "-" + index)
    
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

# Treatment
## Treatment-Sewershed-Prefix
### Code Snippet:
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
## Treatment-IDindex
### Code Snippet:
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
## Treatment-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","TREAT-" + prefix + "-" + index)
    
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

# Vault
## Vault-Sewershed-Prefix
### Code Snippet:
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
## Vault-IDindex
### Code Snippet:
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
## Vault-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","VT-" + prefix + "-" + index)
    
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

# Cleanout
## Cleanout-Sewershed-Prefix
### Code Snippet:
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
## Cleanout-IDindex
### Code Snippet:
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
## Cleanout-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","CO-" + prefix + "-" + index)
    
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

# Backflow Preventer
## Backflow Preventer-Sewershed-Prefix
### Code Snippet:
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
## Backflow Preventer-IDindex
### Code Snippet:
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
## Backflow Preventer-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","BFP-" + prefix + "-" + index)
    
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

# Grease Trap
## Grease Trap-Sewershed-Prefix
### Code Snippet:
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
## Grease Trap-IDindex
### Code Snippet:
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
## Grease Trap-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","GT-" + prefix + "-" + index)
    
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

# Controllable Valve
## Controllable Valve-Sewershed-Prefix
### Code Snippet:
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
## Controllable Valve-IDindex
### Code Snippet:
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
## Controllable Valve-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","CVAL-" + prefix + "-" + index)
    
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

# Relief Valve
## Relief Valve-Sewershed-Prefix
### Code Snippet:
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
## Relief Valve-IDindex
### Code Snippet:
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
## Relief Valve-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","RVAL-" + prefix + "-" + index)
    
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

# Meter
## Meter-Sewershed-Prefix
### Code Snippet:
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
## Meter-IDindex
### Code Snippet:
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
## Meter-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","MTR-" + prefix + "-" + index)
    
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

# Fitting
## Fitting-Sewershed-Prefix
### Code Snippet:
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
## Fitting-IDindex
### Code Snippet:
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
## Fitting-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","FIT-" + prefix + "-" + index)
    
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

# Discharge
## Discharge-Sewershed-Prefix
### Code Snippet:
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
## Discharge-IDindex
### Code Snippet:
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
## Discharge-AssetID
### Code Snippet:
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

    return iif(IsEmpty($Feature["assetid"]),"ERROR","DIS-" + prefix + "-" + index)
    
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

# Sewer Gravity Main
## Sewer Gravity Main-Sewershed-Prefix
### Code Snippet:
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
## Sewer Gravity Main-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countlines = Count(featuresinshed)

    return countlines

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
## Sewer Gravity Main-AssetID
### Code Snippet:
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
    var countlines = Count(featuresinshed)
    var index = countlines

        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","SGM-" + prefix + "-" + index)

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

# Sewer Force Main
## Sewer Force Main-Sewershed-Prefix
### Code Snippet:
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
## Sewer Force Main-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countlines = Count(featuresinshed)

    return countlines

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
## Sewer Force Main-AssetID
### Code Snippet:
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
    var countlines = Count(featuresinshed)
    var index = countlines

        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","SFM-" + prefix + "-" + index)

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

# Lateral
## Lateral-Sewershed-Prefix
### Code Snippet:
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
## Lateral-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countlines = Count(featuresinshed)

    return countlines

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
## Lateral-AssetID
### Code Snippet:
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
    var countlines = Count(featuresinshed)
    var index = countlines

        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","LAT-" + prefix + "-" + index)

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

# Casing
## Casing-Sewershed-Prefix
### Code Snippet:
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
## Casing-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countpolygons = Count(featuresinshed)

    return sum((countpolygons)+1)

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
## Casing-AssetID
### Code Snippet:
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
    var countpolygons = Count(featuresinshed)
    var index = sum((countpolygons)+1)

        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","CAS-" + prefix + "-" + index)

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

# Treatment Plant
## Treatment Plant-Sewershed-Prefix
### Code Snippet:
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
## Treatment Plant-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countpolygons = Count(featuresinshed)

    return sum((countpolygons)+1)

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
## Treatment Plant-AssetID
### Code Snippet:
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
    var countpolygons = Count(featuresinshed)
    var index = sum((countpolygons)+1)

        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","TP-" + prefix + "-" + index)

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

# Vault Boundary
## Vault Boundary-Sewershed-Prefix
### Code Snippet:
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
## Vault Boundary-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countpolygons = Count(featuresinshed)

    return sum((countpolygons)+1)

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
## Vault Boundary-AssetID
### Code Snippet:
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
    var countpolygons = Count(featuresinshed)
    var index = sum((countpolygons)+1)

        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","VTB-" + prefix + "-" + index)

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

# Sewer Lift Station Boundary
## Sewer Lift Station Boundary-Sewershed-Prefix
### Code Snippet:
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
## Sewer Lift Station Boundary-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    var zones = FeatureSetByName($datastore,"Service Territory",["idindex"],true)
    var intersectingZones = Intersects(zones,Geometry($feature))
    var matchedZone = First(intersectingZones)

    var fullfeatureset = Getfeatureset($feature);
    var featuresinshed = Intersects(fullfeatureset, matchedzone)

    var countpolygons = Count(featuresinshed)

    return sum((countpolygons)+1)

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
## Sewer Lift Station Boundary-AssetID
### Code Snippet:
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
    var countpolygons = Count(featuresinshed)
    var index = sum((countpolygons)+1)

        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","LSB-" + prefix + "-" + index)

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

# Service Territory
## Service Territory-IDindex
### Code Snippet:
    if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    Sum(MAX(FeatureSetByName($datastore,"Service Territory"),"idindex")+1)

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
## Service Territory-AssetID
### Code Snippet:
     if ($editContext.editType == "INSERT") {
        //code if the edit is an insert
    
    var index = Sum(MAX(FeatureSetByName($datastore,"Service Territory"),"idindex")+1)
        //ASSETID INFO

    return iif(IsEmpty($Feature["assetid"]),"ERROR","ST-" + index)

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


















































