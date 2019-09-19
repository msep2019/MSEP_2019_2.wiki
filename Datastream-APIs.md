**Create datastream**
- URL: http://host:port/req/datastreams
- Method: POST
- Input body JSON

```
{
	"name":"Datastream for ambient temperature from sensor 4",
	"description":"Sensor at gate 4",
	"sensor":
		{"@iot.id":"5d82f89bc00df02bf0b36495"},
	"thing":
		{"@iot.id":"5d5d66917b112c09482d61cf"}
}
```
- Output: the created datastream in JSON

**Get all datastreams**
- URL: http://host:port/req/datastreams
- Method: GET
- Output JSON

```
[
    {
        "@iot.id": "5d5d6bb86098f91c801fcaae",
        "@iot.selfLink": "localhost:5000/req/datastreams(5d5d6bb86098f91c801fcaae)",
        "sensor@iot.navigationLink": "datastreams(5d5d6bb86098f91c801fcaae)/sensor",
        "thing@iot.navigationLink": "datastreams(5d5d6bb86098f91c801fcaae)/thing",
        "observations@iot.navigationLink": "datastreams(5d5d6bb86098f91c801fcaae)/observations",
        "name": "Datastream for light from sensor 4",
        "description": "Sensor at gate 4"
    }
]
```
**Get datastream observations**
- URL: http://host:port/req/datastreams(5d82f8d7c00df02bf0b36496)/observations?$filter=result gt 16.64&$orderby=resultTime desc
- Method: GET
Supported query parameters
- $orderby=resultTime desc/asc
- $top=10
- $filter=result gt 16

Supported functions in filter: gt, ge, lt, le, and, or. Other functions will be supported in next release.
- Output JSON:
```
[
    {
        "@iot.id": "urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-5d82f8d7c00df02bf0b36496-1567089715245388031",
        "@iot.selfLink": "localhost:5000/req/observations(urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-5d82f8d7c00df02bf0b36496-1567089715245388031)",
        "datastream@iot.navigationLink": "observations(urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-5d82f8d7c00df02bf0b36496-1567089715245388031)/datastream",
        "phenomenonTime": "2019-08-29T14:41:55.245Z",
        "resultTime": "2019-08-29T14:41:55.245Z",
        "result": 16.65
    },
    {
        "@iot.id": "urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-5d82f8d7c00df02bf0b36496-1567089713235493659",
        "@iot.selfLink": "localhost:5000/req/observations(urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-5d82f8d7c00df02bf0b36496-1567089713235493659)",
        "datastream@iot.navigationLink": "observations(urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-5d82f8d7c00df02bf0b36496-1567089713235493659)/datastream",
        "phenomenonTime": "2019-08-29T14:41:53.235Z",
        "resultTime": "2019-08-29T14:41:53.235Z",
        "result": 16.65
    }
]
```

**Get sensor of datastream**
- URL: http://localhost:5000/req/datastreams(5d5d6bb86098f91c801fcaae)/sensor
- Method: GET
- Output JSON:
```
{
    "@iot.id": "5d5d668c7b112c09482d61ce",
    "@iot.selfLink": "localhost:5000/req/sensors(5d5d668c7b112c09482d61ce)",
    "datastreams@iot.navigationLink": "sensors(5d5d668c7b112c09482d61ce)/datastreams",
    "name": "f0:f8:f2:86:7a:82 - Light sensor",
    "description": "SensorTag f0:f8:f2:86:7a:82, light sensor",
    "encodingType": "application/pdf",
    "metadata": "http://example.org/TMP35_36_37.pdf"
}
```

**Get thing of datastream**
- URL: http://localhost:5000/req/datastreams(5d5d6bb86098f91c801fcaae)/thing
- Method: GET
- Output JSON:
```
{
    "@iot.id": "5d5d66917b112c09482d61cf",
    "@iot.selfLink": "localhost:5000/req/things(5d5d66917b112c09482d61cf)",
    "locations@iot.navigationLink": "things(5d5d66917b112c09482d61cf)/locations",
    "historicalLocations@iot.navigationLink": "things(5d5d66917b112c09482d61cf)/historicalLocations",
    "datastreams@iot.navigationLink": "things(5d5d66917b112c09482d61cf)/datastreams",
    "name": "SensorTag f0:f8:f2:86:7a:82",
    "description": "SensorTag located in room 1",
    "properties": {
        "owner": "Huy Nguyen",
        "color": "Black"
    }
}
```

**Delete datastream**
- URL: http://localhost:5000/req/datastreams
- Method: DELETE
- Body input JSON: 

```
{
	"@iot.id":"5d5d6bb86098f91c801fcaae"
}
``

