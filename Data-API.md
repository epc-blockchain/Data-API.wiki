Welcome to the Data-API wiki!

This page contains all the API endpoints for Data API.

### Prerequisite

Please get your Project APIKey and project code to use for this Data API.

### Send Project Data

Default Host: https://api.besc.online

```
Endpoint : /project/:projectCodeName

method: "POST",

headers:
{
     'apikey': keyPair.apiKey,
     'Content-Type': 'application/json',
     'checksum' : <sha1_string_of_the_body>
}
```

The format of body:

```
{
    "Project" : "<ProjectCodeName>",
    "DateTime" : "2019-05-23T06:00:00",
    "Devices": [ 
        { 
            "DeviceId": "AC11", 
            "EnergyUsage": 50,
            "EnergySaved": 5,
            "Efficiency": 10,
            "Formulas": []
        },
        {
            "DeviceId": "AC22", 
            "EnergyUsage": 50,
            "EnergySaved": 5,
            "Efficiency": 12,
            "Formulas": [
                {
                   FormulaName : "SampleFormula1",
                   FieldNames : {
                       anyFieldNameX : 10
                       anyFieldNameY : 100
                   }
                }
            ]
        }
    ], 
    "TotalEnergyUsage": 100.0, 
    "TotalEnergySaved": 10,
    "AverageRT": 88.0, 
    "Geolocation": "101.1212, 112.1133"
}
```

### 