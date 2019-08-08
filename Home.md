# MQTT API
There are many MQTT client libraries in different programming languages available. Check out this list . You will need the following information to connect to the server and start sending data
* Server Host / Port
* API Key
* Gateway HID
* Device HID

## Example of MQTT server host
* ssl://mqtt-<zone>.arrowconnect.io:8833
* tcp://mqtt-<zone>.arrowconnect.io:1883

### MQTT username
<vhost>:<gatewayHid>
Example:
/pegasus:234e48699a003eba1cff4edb1a0416eaafbd2781

### MQTT password
The gateway apiKey (used with signing request) is used for the MQTT password
Example: 5501f50fdc62aee5d04dbd6a58b68b781ee2aaade8ad1eb24b1e4e77cb282ae2

## MQTT topic format

### MQTT API (Single Mode)
krs/tel/gts/<gatewayHid>
`mosquitto_sub -v -h mqtt-a01.arrowconnect.io -u /pegasus:<gatewayHid>  -P <API Key> -t krs/tel/gts/<gatewayHid>`

### MQTT API (Batch Mode)
krs/tel/bat/gts/<gatewayHid>

`mosquitto_sub -v -h mqtt-a01.arrowconnect.io -u /pegasus:<gatewayHid>  -P <API Key> -t krs/tel/bat/gts/<gatewayHid>`

To subscribe for command being sent back to the device from the cloud, the client needs to subscribe to the following topic
krs/cmd/stg/<gatewayHid>

## Payload Structure
Payload is a JSON document which contains a map of keys to values. All values are in STRING format.

{
	"key1" : "value1",
	"key2" : "value2",
	"key3" : "value3"
}

The key field has the following format. The delimiter is the | (pipe) character
<data-type>|<telemetry-name>
Currently the API supports the following data type values

Data Type - Description

s string
f floating point
b - boolean
d - date
dt - date and time
i2 - 2-tuple of integer values delimited by | (pipe) character
i3 - 3-tuple of integer values delimited by | (pipe) character
f2 - 2-tuple of floating point values delimited by | (pipe) character
f3 - 3-tuple of floating point values delimited by | (pipe) character
bi - binary value
_ reserved for system properties

The raw values of the telemetry need to be converted to STRING format. For binary data type,
encode the byte array with Base64 encoding

The Device HID is a required field and must be included in each payload. The timestamp field is optional, which represents EPOCH in milliseconds. If the timestamp field is omitted, the server will stamp the payload with current time when it's received

Example of a document

{
	"_|deviceHid" : "b35dbeccf8dab2aaae5e58bbee2405843f8c95c1",
	"_|timestamp" : "1500617108052",
	"s|color" : "red",
	"i|counter" : "1246",
	"f|temperature" : "60.5",
	"b|valid" : "true",
	"d|expiredDate" : "09/01/2016",
	"i2|dimension" : "1920|1080",
	"f3|3dCoords" : "23.3|24.2|83.1",
}