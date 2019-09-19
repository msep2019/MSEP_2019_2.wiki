These APIs belong to project: sensor-data-service-v2
**Create sensor**
- URL: http://host:port/req/sensors
- Method: POST
- Input body JSON

```
{
	"name":"f0:f8:f2:86:7a:82 - Temperature sensor",
	"description":"SensorTag f0:f8:f2:86:7a:82, temperature sensor",
	"encodingType":"application/pdf",
	"metadata": "http://example.org/TMP35_36_37.pdf"
}
```
- Output body JSON: the created sensor information

**Get all sensors**
- URL: http://host:port/req/sensors
- Method: GET
- Output JSON
```
[
    {
        "@iot.id": "5d5d630e84cdbd36d83459c1",
        "@iot.selfLink": "localhost:5000/req/sensors(5d5d630e84cdbd36d83459c1)",
        "datastreams@iot.navigationLink": "sensors(5d5d630e84cdbd36d83459c1)/datastreams",
        "name": "f0:f8:f2:86:7a:82 - Light sensor",
        "description": "SensorTag f0:f8:f2:86:7a:82, light sensor",
        "encodingType": "application/pdf",
        "metadata": "http://example.org/TMP35_36_37.pdf"
    }
]
```
**Get sensor datastream**
- URL: http://host:port/req/sensors(sensor_id)/datastreams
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

**Delete Sensor**
- URL: http://host:port/req/sensors
- Method: DELETE
- Input JSON
```
{
	"@iot.id":"5d5d5b0b8bb5cd1eac6b2a87"
}
```