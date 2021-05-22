
Logs are important part of device __diagnostics__ The device when running generates (locally) a ton of log entries with `criticality` and `timestamp`. Such a log dump when sent to the cloud can be sliced/diced to get fair idea of the device-working on the ground. Logs can be visible to the user and also the admin. API expects the log dump to be in a certain format, also in valid JSON datashape. We cannot afford to have all the logs for all the devices being dumped on the cloud at all times. This would mean we need a mechanism of limiting the logs on the server timely.

### Posting a dump of device logs on the cloud:
--------

Here below you can post a new dump of logs to the server in a single request. All the logs that are month old will be dropped from the database with this.
> Example: If we send in this request at say 15-MAY-2021, all the log dump before 15-APR-2021 will be cleared. 

- Device log push is automated, scheduled to be done every 15 mins
- Device log file on the ground is cleared once the logs are posted 
- Log datashape is freestyle JSON, all the valid JSON datatypes are allowed in as log content, keys though will be strictly `string`

```
<!-- notice how the serial of the device is a part of the data payload -->
POST http://localhost/api/v1/logs HTTP/1.1
Content-Type: application/json

{
    "serial":"000000007920365c",
    "logdata":[{"level":"info","msg":"Verbose logging","time":"2021-05-16T09:07:57+05:30"}, 
    {"flog":true,"level":"info","msg":"Starting autolumin module","time":"2021-05-16T09:07:57+05:30","verbose":true}, 
    {"level":"info","msg":"Relayboard server: initializing...","time":"2021-05-16T09:07:57+05:30"}, 
    {"level":"info","msg":"Starting SrvRelay..","status":{"IN1":0,"IN2":0,"IN3":0,"IN4":0},"time":"2021-05-16T09:07:57+05:30"}, 
    {"level":"info","msg":"Verbose logging","time":"2021-05-16T09:07:59+05:30"}, 
    {"flog":true,"level":"info","msg":"Starting autolumin module","time":"2021-05-16T09:07:59+05:30","verbose":true}, 
    {"level":"info","msg":"Verbose logging","time":"2021-05-16T09:08:00+05:30"}, 
    {"level":"info","msg":"Now authenticating the device...","time":"2021-05-16T09:08:00+05:30"}, 
    {"level":"info","lock":false,"msg":"Device authenticated","serial":"000000007920365b","time":"2021-05-16T09:08:01+05:30","user":"kneerunjun@gmail.com"}, 
    {"level":"info","msg":"Now trying to verify registration of the device with luminapi...","time":"2021-05-16T09:08:01+05:30"}, 
    {"level":"info","msg":"Done registering the device withg luminapi","time":"2021-05-16T09:08:02+05:30"}, 
    {"fields.msg":"{\"auth\":true,\"reg\":true,\"serial\":\"000000007920365b\"}","level":"info","msg":"Now sending to socket","time":"2021-05-16T09:08:02+05:30"}, 
    {"level":"warning","msg":"srvauth: now closing service..","time":"2021-05-16T09:08:02+05:30"}, 
    {"level":"info","msg":"Now setting up the mqtt listener loop..","serial":"000000007920365b","time":"2021-05-16T09:08:02+05:30"}, 
    {"level":"debug","msg":"Starting: 07:00 PM - 09:15 PM [IN1 IN2 IN3 IN4] [IN1 IN2 IN3 IN4]","time":"2021-05-16T09:08:02+05:30"}, 
    {"level":"debug","msg":"Near: 09:15 PM, [IN1 IN2 IN3 IN4] Far: 07:00 PM, [IN1 IN2 IN3 IN4] Pre: 0 Post: 35518\n","time":"2021-05-16T09:08:02+05:30"}, 
    {"level":"debug","msg":"map[IN1:0 IN2:0 IN3:0 IN4:0]","time":"2021-05-16T09:08:02+05:30"}, 
    {"level":"info","msg":"Subscribed to topic: 000000007920365b/schedules","time":"2021-05-16T09:08:02+05:30","topic":"000000007920365b/schedules"}, 
    {"level":"warning","msg":"System system interruption","time":"2021-05-16T09:08:06+05:30"}, 
    {"level":"warning","msg":"Now closing all tasks..","time":"2021-05-16T09:08:06+05:30"}, 
    {"level":"warning","msg":"System system interruption","time":"2021-05-16T09:08:17+05:30"}, 
    {"level":"warning","msg":"Now closing all tasks..","time":"2021-05-16T09:08:17+05:30"}, 
    {"level":"warning","msg":"SrvRelay: Interrupt!, now quitting..","time":"2021-05-16T09:08:18+05:30"}, 
    {"level":"warning","msg":"Now shutting down the RelayBoardOLED ..","time":"2021-05-16T09:08:18+05:30"}, 
    {"level":"warning","msg":"Now shutting down the relay IN1 ..","time":"2021-05-16T09:08:18+05:30"}, 
    {"level":"warning","msg":"Now shutting down the relay IN2 ..","time":"2021-05-16T09:08:18+05:30"}, 
    {"level":"warning","msg":"Now shutting down the relay IN3 ..","time":"2021-05-16T09:08:18+05:30"}, 
    {"level":"warning","msg":"Now shutting down the relay IN4 ..","time":"2021-05-16T09:08:18+05:30"}, 
    {"level":"warning","msg":"Relayboard server: quitting...","time":"2021-05-16T09:08:18+05:30"}]
}
```

#### Missing device serial:
____

Serial of the device when _posting_ the log dump is part of the payload, missing the device serial will result in an error since logs can be dumped only against registered devices


#### Device is not yet registered:
___

_Posting_ log dump against random devie serial also results in the same error as above

```
POST http://localhost/api/v1/logs HTTP/1.1
Content-Type: application/json

{
    "serial":"000000007920365y",
    ...
}
```

```
HTTP/1.1 404 Not Found
Server: nginx
Date: Sat, 22 May 2021 13:58:59 GMT
Content-Type: application/json
Content-Length: 72
Connection: close
Access-Control-Allow-Headers: *
Access-Control-Allow-Methods: *
Access-Control-Allow-Origin: *

{
  "message": "Device you are looking for is not registered\n6b23163132eb"
}
```

### Getting the logs of certain devices 
---------
Just as you can pump in the log dumps, you can also __pull out log dumps from the server__.  This can to a large level help you ascertain that the device is working well/as intended. Device logs have level of severity and such the API also allows to filter the logs on that. See the below how you can 

- Get all the logs (NOT recommended)
- Get all the warnings
- Get all the infos 

_Replace the device ID with the serial of the device you are looking to query_
```
###
GET http://localhost/api/v1/logs/000000007920365b HTTP/1.1

###
GET http://localhost/api/v1/logs/000000007920365b?q=warning HTTP/1.1

###
GET http://localhost/api/v1/logs/000000007920365b?q=info HTTP/1.1
```


### Device logs on the cloud:

Devices from the ground push up logs. This helps the user have a confirmation handle on the commands sent, and also for the admin to peep into the device at any time. Devices are programmed to log all major actions with a level of severity and time stamp at all times. The local file is periodically dumped on the cloud server and thus the device can save some space on the meagre uSD card it operates on. 

On the api we have this underlying the router:

```go
logs := r.Group("/logs")
logs.Use(dbConnect())
logs.GET("/:serial", HndlDeviceLogs())
logs.POST("/:serial", HndlDeviceLogs())
```
Client can `GET` and `POST` log dumps to an API - this is classified for the device by the serial number

```go 
func HndlDeviceLogs() gin.HandlerFunc {
	return func(c *gin.Context) {
        .........
        if errx.DigestErr(devreg.AppendDeviceLog(serial, ld.Data), c) != 0 {
			return
		}
        .........
    }
}
```
Handler function has no tricks, st.fwd

```go
type DevRegsColl struct {
	*mgo.Collection
}

func (drc *DevRegsColl) AppendDeviceLog(serial string, logs []map[string]interface{}) error{}
```

If all the devices continue to dump their log data on the cloud this can lead a burden on the storage space quite early. Hence for each `POST` of a new device dump, old log data is cleared off the database __forever__. Not all the log data is cleared though. Log data that is atleast a month old is dropped everytime the device sends in new data
