> **Add Thing**
- URL: http://host:port/req/things
- Method: POST
- Input body JSON:
```
{
	"name":"SensorTag f0:f8:f2:86:7a:82",
	"description":"SensorTag located in room 1",
	"properties" : {
		"owner":"Huy Nguyen",
		"color":"Black"
	}
}
```

**Get Thing**
- URL: http://host:port/req/things(thing_id)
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
