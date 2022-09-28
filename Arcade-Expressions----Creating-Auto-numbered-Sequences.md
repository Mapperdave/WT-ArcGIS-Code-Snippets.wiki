# Creating Auto numbered Sequences:

## Table of Contents
> ### <details><summary>[Function Definitions](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/Arcade-Expressions----Creating-Auto-numbered-Sequences/#function-definitions-1)</summary><ul><li>[Logical Arcade Function: _IIF_](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/Arcade-Expressions----Creating-Auto-numbered-Sequences/#logical-arcade-function-iif)</li><li>[Data Arcade Function: _FeatureSetByName_](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/Arcade-Expressions----Creating-Auto-numbered-Sequences/#data-arcade-function-featuresetbyname)</li></ul></details>
> ### [Creating Auto numbered Sequences](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/Arcade-Expressions----Creating-Auto-numbered-Sequences/#creating-auto-numbered-sequences-)

***

## Function Definitions <p align="right">[^Top](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/Arcade-Expressions----Creating-Auto-numbered-Sequences#creating-auto-numbered-sequences)</p>
### Logical Arcade Function: _IIF_
* **Function:** [IIF](https://developers.arcgis.com/arcade/function-reference/logical_functions/#iif)
* **Model:** ```IIf``` ( ```condition``` , ```trueValue``` , ```falseValue``` ) -> Data Type: [Any](https://developers.arcgis.com/arcade/guide/types/#any)

**Description:** Returns a given value if a conditional expression evaluates to ```true```, and returns an alternate value if that condition evaluates to ```false```.

**Parameters:**

<ul><li>condition</li>

Data Type: [Boolean](https://developers.arcgis.com/arcade/guide/types/#boolean) - A logical expression that must evaluate to ```true``` or ```false```.

<li>trueValue</li>

Data Type: [Any](https://developers.arcgis.com/arcade/guide/types/#any) - The value to return if the ```condition``` evaluates to ```true```. This may be a value of any type.

<li>falseValue</li>

Data Type: [Any](https://developers.arcgis.com/arcade/guide/types/#any) - The value to return if the ```condition``` evaluates to ```false```. This may be a value of any type.

<li>Return value</li>

Data Type: [Any](https://developers.arcgis.com/arcade/guide/types/#any) If ```condition``` is ```true```, then the ```trueValue``` is returned. Otherwise, the value of ```falseValue``` is returned.</ul>

**Example**
```
// returns 'below' if the value is less than 1,000,000.
// if the value is more than 1,000,000, then returns 'above'
var population = $feature.POP_2007;
IIf(population < 1000000, 'below', 'above');
```

***

### Data Arcade Function: _FeatureSetByName_
* **Function:** [FeatureSetByName](https://developers.arcgis.com/arcade/function-reference/data_functions/#featuresetbyname)
* **Model:** ```FeatureSetByName``` ( ```featureSetCollection``` , ```title``` , ```fields?``` , ```includeGeometry?``` ) -> Data Type: [FeatureSet](https://developers.arcgis.com/arcade/guide/types/#featureset)

[Since version 1.5](https://developers.arcgis.com/arcade/guide/version-matrix/)

**Profiles:** [Attribute Rules](https://developers.arcgis.com/arcade/guide/profiles/#attribute-rules) | [Dashboard Data](https://developers.arcgis.com/arcade/guide/profiles/#dashboard-data) | [Popups](https://developers.arcgis.com/arcade/guide/profiles/#popups) | [Field Calculation](https://developers.arcgis.com/arcade/guide/profiles/#field-calculation) | [Form Calculation](https://developers.arcgis.com/arcade/guide/profiles/#form-calculation) | [Tasks](https://developers.arcgis.com/arcade/guide/profiles/#tasks)

**Description:** Creates a FeatureSet from a Feature Layer based on its name within a map or feature service. Keep in mind this name is not necessarily unique. It is therefore more appropriate to create a FeatureSet using FeatureSetById(). Limiting the number of fields in the FeatureSet and excluding the geometry can improve the performance of the script.

**Parameters:**

<ul><li>featureSetCollection</li>

Data Type: [FeatureSetCollection](https://developers.arcgis.com/arcade/guide/types/#featuresetcollection) - The map or feature service containing one or more layers from which to create a FeatureSet. Typically, this value is the ```$map``` or ```$datastore``` global.

<li>title</li> 

Data Type: [Text](https://developers.arcgis.com/arcade/guide/types/#text) - The title of the layer within the given ```map```. This layer must be created from a feature service; feature collections are not supported. _Please note that this value must be a string literal._

<li>fields (Optional)</li> 

Data Type: [Array](https://developers.arcgis.com/arcade/guide/types/#array)<[Text](https://developers.arcgis.com/arcade/guide/types/#text)> - The fields to include in the FeatureSet. By default, all fields are included. To request all fields in the layer, set this value to ```['*']```. Limiting the number of fields improves the performance of the script.

<li>includeGeometry (Optional)</li> 

Data Type: [Boolean](https://developers.arcgis.com/arcade/guide/types/#boolean) - Indicates whether to include the geometry in the features. By default, this is ```true```. For performance reasons, you should only request the geometry if necessary, such as for use in geometry functions.

<li>Return value</li> 

Data Type: [FeatureSet](https://developers.arcgis.com/arcade/guide/types/#featureset)</ul>

**Example**
Returns the number of features in the layer with the title 'Bike routes' in the given map.
```
var features = FeatureSetByName($map,'Bike routes', ['*'], true);
Count(features);
```

***

## Creating Auto numbered Sequences <p align="right">[^Top](https://github.com/Mapperdave/WT-ArcGIS-Code-Snippets/wiki/Arcade-Expressions----Creating-Auto-numbered-Sequences#creating-auto-numbered-sequences)</p>

### Data Model:

// The Overall function is ```IIf```( ```condition``` , ```trueValue``` , ```falseValue``` ) -> [Any](https://developers.arcgis.com/arcade/guide/types/#any)

<ul><li>// Begin with:</li>

```IIF``` (

<li>// condition Statement: determine if the entire layer is empty or not;</li>

```IsEmpty``` ( ```FeatureSetByName``` ( ```$datastore``` ," ```insert layer name``` ")),

<li>// trueValue Value: set "layer is empty" values to "1";</li>

```"1"``` ,

<li>// falseValue Value: This is actually another IIF Function;</li>

IIF(IsEmpty($feature["**[insert sequence field]**"]),Sum(MAX(FeatureSetByName($datastore,"LandUseViolations"),"Case_Docket")+1),$Feature["Case_Docket"]))


### Working Code:
```
// Determine if the entire data set is empty or not; if so start at 1

IIF(IsEmpty(FeatureSetByName($datastore,"LandUseViolations")),"1",IIF(IsEmpty($feature["Case_Docket"]),
Sum(MAX(FeatureSetByName($datastore,"LandUseViolations"),"Case_Docket")+1),$Feature["Case_Docket"]))
```
