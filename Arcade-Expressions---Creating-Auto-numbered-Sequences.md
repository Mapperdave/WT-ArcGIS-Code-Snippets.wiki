# Fetching Parcel Information:

## Table of Contents
> * ### [Fetch Property Address](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/_new#fetch-property-address-1)
> * ### [Fetch Parcel ID Number](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/_new#fetch-parcel-id-number-1)
> * ### [Fetch Property Owner Name](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/_new#fetch-property-owner-name-1)
> * ### [Fetch Property Owner Add1](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/_new#fetch-property-owner-add1-1)
> * ### [Fetch Property Owner Add2](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/_new#fetch-property-owner-add2-1)
> * ### [Fetch Property Owner Add3](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/_new#fetch-property-owner-add3-1)

***

## Fetch Property Address

### Data Model:

// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, '_**[insert parcel layer name here]**_', ['_**[insert field name of property address attribute]**_'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Address of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['_**[insert field name of property address attribute]**_']
} else {
    return null
}


### Working Code:
```
// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, 'Parcels', ['site'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Address of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['site']
} else {
    return null
}
```

## Fetch Parcel ID Number

### Data Model:

// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, '_**[insert parcel layer name here]**_', ['_**[insert field name of Parcel ID Number attribute]**_'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Parcel ID Number of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['_**[insert field name of Parcel ID Number attribute]**_']
} else {
    return null
}


### Working Code:
```
// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, 'Parcels', ['oldpin'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Parcel ID Number of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['oldpin']
} else {
    return null
}
```

## Fetch Property Owner Name

// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, '_**[insert parcel layer name here]**_', ['_**[insert field name of Property Owner Name attribute]**_'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Name of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['_**[insert field name of Property Owner Name attribute]**_']
} else {
    return null
}


### Working Code:
```
// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, 'Parcels', ['name'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Name of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['name']
} else {
    return null
}
```

## Fetch Property Owner Add1

// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, '_**[insert parcel layer name here]**_', ['_**[insert field name of Property Owner Address 1 attribute]**_'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Address 1 of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['_**[insert field name of Property Owner Address 1 attribute]**_']
} else {
    return null
}


### Working Code:
```
// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, 'Parcels', ['add1'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Address 1 of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['add1']
} else {
    return null
}
```

## Fetch Property Owner Add2

// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, '_**[insert parcel layer name here]**_', ['_**[insert field name of Property Owner Address 2 attribute]**_'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Address 2 of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['_**[insert field name of Property Owner Address 2 attribute]**_']
} else {
    return null
}


### Working Code:
```
// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, 'Parcels', ['add2'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Address 2 of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['add2']
} else {
    return null
}
```

## Fetch Property Owner Add3

// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, '_**[insert parcel layer name here]**_', ['_**[insert field name of Property Owner Address 3 attribute]**_'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Address 3 of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['_**[insert field name of Property Owner Address 3 attribute]**_']
} else {
    return null
}


### Working Code:
```
// Create a feature set using the 'Parcels' layer in the map

var parcels = FeatureSetByName($map, 'Parcels', ['add3'])

// Intersect the current location with the parcels and 
// get the first parcel

var parcel = First(Intersects($feature, parcels))

// If the current location does intersect a feature, 
// return the Property Owner Address 3 of the parcel. Otherwise, return null

if (!IsEmpty(parcel)) {
    return parcel['add3']
} else {
    return null
}
```
