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

# Sewer Gravity Main
## Sewer Gravity Main-Sewershed-Prefix
## Sewer Gravity Main-IDindex
## Sewer Gravity Main-AssetID

# Sewer Force Main
## Sewer Force Main-Sewershed-Prefix
## Sewer Force Main-IDindex
## Sewer Force Main-AssetID

# Lateral
## Lateral-Sewershed-Prefix
## Lateral-IDindex
## Lateral-AssetID

# Casing
## Casing-Sewershed-Prefix
## Casing-IDindex
## Casing-AssetID

# Treatment Plant
## Treatment Plant-Sewershed-Prefix
## Treatment Plant-IDindex
## Treatment Plant-AssetID

# Vault Boundary
## Vault Boundary-Sewershed-Prefix
## Vault Boundary-IDindex
## Vault Boundary-AssetID

# Sewer Lift Station Boundary
## Sewer Lift Station Boundary-Sewershed-Prefix
## Sewer Lift Station Boundary-IDindex
## Sewer Lift Station Boundary-AssetID



























































