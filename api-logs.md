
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

