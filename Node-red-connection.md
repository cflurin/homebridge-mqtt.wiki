The example-flow demonstrates a bi-directional communication between node-red and homebridge-mqtt:

![office_lamp](https://cloud.githubusercontent.com/assets/5056710/17457599/f101a8f6-5bfc-11e6-84b2-277879fc5657.jpg)

* add the accessory office_temp

```
topic: homebridge/to/add
payload: {"name":"office_lamp","service":"Switch"}
```

* now you can set office_lamp to on (true) or off (false)

```
topic: homebridge/to/set
payload: {"name":"office_lamp","characteristic":"On","value":true}
or
payload: {"name":"office_lamp","characteristic":"On","value":false}
```

* diplay the messages from homebridge-mqtt in the debug tab:

```
topic: homebridge/from/#
````
* To test this example flow copy the code and import it into node-red.

Replace `127.0.0.1` with the ip-address of your broker. 

```javascript
[{
	"id": "e7780b08.d71218",
	"type": "mqtt out",
	"z": "3ad54feb.9f331",
	"name": "",
	"topic": "homebridge/to/add",
	"qos": "",
	"retain": "",
	"broker": "d6b85e12.ce3f5",
	"x": 430,
	"y": 180,
	"wires": []
}, {
	"id": "3848b0d8.278f2",
	"type": "inject",
	"z": "3ad54feb.9f331",
	"name": "add office_lamp",
	"topic": "",
	"payload": "{\"name\":\"office_lamp\",\"service\":\"Switch\"}",
	"payloadType": "json",
	"repeat": "",
	"crontab": "",
	"once": false,
	"x": 120,
	"y": 180,
	"wires": [
		["e7780b08.d71218"]
	]
}, {
	"id": "651d5f69.64441",
	"type": "mqtt out",
	"z": "3ad54feb.9f331",
	"name": "",
	"topic": "homebridge/to/set",
	"qos": "",
	"retain": "",
	"broker": "2c2fd126.58c5ae",
	"x": 430,
	"y": 240,
	"wires": []
}, {
	"id": "bdba88fe.4245e8",
	"type": "inject",
	"z": "3ad54feb.9f331",
	"name": "office_lamp on",
	"topic": "",
	"payload": "{\"name\":\"office_lamp\",\"characteristic\":\"On\",\"value\": true}",
	"payloadType": "json",
	"repeat": "",
	"crontab": "",
	"once": false,
	"x": 120,
	"y": 240,
	"wires": [
		["651d5f69.64441"]
	]
}, {
	"id": "88f5069d.fbfe38",
	"type": "inject",
	"z": "3ad54feb.9f331",
	"name": "office_lamp off",
	"topic": "",
	"payload": "{\"name\":\"office_lamp\",\"characteristic\":\"On\",\"value\": false}",
	"payloadType": "json",
	"repeat": "",
	"crontab": "",
	"once": false,
	"x": 120,
	"y": 280,
	"wires": [
		["651d5f69.64441"]
	]
}, {
	"id": "d6b85e12.ce3f5",
	"type": "mqtt-broker",
	"z": "3ad54feb.9f331",
	"broker": "127.0.1.1",
	"port": "1883",
	"clientid": "",
	"usetls": false,
	"compatmode": true,
	"keepalive": "60",
	"cleansession": true,
	"willTopic": "",
	"willQos": "0",
	"willPayload": "",
	"birthTopic": "",
	"birthQos": "0",
	"birthPayload": ""
}, {
	"id": "2c2fd126.58c5ae",
	"type": "mqtt-broker",
	"z": "44735c9c.d8a4b4",
	"broker": "127.0.0.1",
	"port": "1883",
	"clientid": "",
	"usetls": false,
	"compatmode": true,
	"keepalive": "60",
	"cleansession": true,
	"willTopic": "",
	"willQos": "0",
	"willPayload": "",
	"birthTopic": "",
	"birthQos": "0",
	"birthPayload": ""
}]
```