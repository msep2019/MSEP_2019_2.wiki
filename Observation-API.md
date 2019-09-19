**Get all observations**
- URL: http://host:port/req/observations?$top=3&$filter=result gt 15
- Method: GET
- Body JSON:
```
[
    {
        "@iot.id": "urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-2019-08-29T14:41:37.080Z",
        "@iot.selfLink": "localhost:5000/req/observations(urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-2019-08-29T14:41:37.080Z)",
        "datastream@iot.navigationLink": "observations(urn:dev:mac:f0:f8:f2:86:7a:82-ambient_temp-2019-08-29T14:41:37.080Z)/datastream",
        "phenomenonTime": "2019-08-29T14:41:37.080Z",
        "resultTime": "2019-08-29T14:41:37.080Z",
        "result": 16.64
    },
    {
        "@iot.id": "urn:dev:mac:f0:f8:f2:86:7a:82-battery-2019-08-29T14:41:37.080Z",
        "@iot.selfLink": "localhost:5000/req/observations(urn:dev:mac:f0:f8:f2:86:7a:82-battery-2019-08-29T14:41:37.080Z)",
        "datastream@iot.navigationLink": "observations(urn:dev:mac:f0:f8:f2:86:7a:82-battery-2019-08-29T14:41:37.080Z)/datastream",
        "phenomenonTime": "2019-08-29T14:41:37.080Z",
        "resultTime": "2019-08-29T14:41:37.080Z",
        "result": 76
    }
]
```
**Get observation by id**
- URL: http://host:port/req/observations(urn:dev:mac:f0:f8:f2:86:7a:82-light-5d5d6bb86098f91c801fcaae-1567089697080787897)
- Method: GET
- Output JSON
```

```
**Get observation datastream**
- URL: http://host:port/req/observations(urn:dev:mac:f0:f8:f2:86:7a:82-light-5d5d6bb86098f91c801fcaae-1567089697080787897)/datastream
- Method: GET
- Output JSON:
```
{
    "@iot.id": "5d5d6bb86098f91c801fcaae",
    "@iot.selfLink": "localhost:5000/req/datastreams(5d5d6bb86098f91c801fcaae)",
    "sensor@iot.navigationLink": "datastreams(5d5d6bb86098f91c801fcaae)/sensor",
    "thing@iot.navigationLink": "datastreams(5d5d6bb86098f91c801fcaae)/thing",
    "observations@iot.navigationLink": "datastreams(5d5d6bb86098f91c801fcaae)/observations",
    "name": "Datastream for light from sensor 4",
    "description": "Sensor at gate 4"
}
```