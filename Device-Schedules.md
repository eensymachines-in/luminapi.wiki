> This piece of documentation is for developers of the web
> 
#### Editing the schedules:
----------
One or more schedules on each of the devices can be edited and then synced back on the device. 
Schedules on any device are of 2 types

1. *Primary* : These are the ones that are applied across all the nodes. Cannot change the node selection here. Only one schedule per device of this type. When calculating conflicts this cannot be invalidated. A set of schedules has atleast one Primary schedule.
2. *Exceptions*: These are additional ones that are applied atop Primary ones. Can have conflicts, can be mutiple on the same device. When calculating conflicts can be invalidated. A set of schedules can have multiple or no exceptional schedules. 

When editing a primary schedule user can change only the time of operation while the nodes remain disabled for selection. This is cause when on primary schedule all the nodes are to be applied on. Exceptional schedules on the other hand can be changed for the nodes as well as the time of operation.

#### Getting the data from api 
----
`http://localhost/schedules/000000007920365b` typical url like this will enforce downloading the device details for given device id 
`000000007920365b` is the device id we are looking for. `$routeParams.serial` is used to indicate the details of the device being downloaded. -stores away the downloaded data model on the `$scope.dd` This downloaded data model would be then extended to make it compatible as the viewmodel.

```html
<div class="card-body" device-details>
    ...
</div>
```
device details has 2 responsibilities

1. Downloading the device details from the uri id of the device
2. Submit function implementation for patching the modfied device details on the server


```js
srvRefactor($scope).get_object_from_api(function() {
    return srvApi.get_device_schedules($routeParams.serial
}, function() {
    console.error("Failed to get device schedules");
}, "dd")
```

Above changes on `$scope.dd` are watched and then device details `dd` is downloaded it would slap (extend) more functionalit on it. `.submit` is when the client would want to patch the changes on the schedules back to the API.
```js
$scope.$watch("dd", function(after, before) {
    if (after !== null && after !== undefined) {
        /*submit allows the device details to be submitted to the api after the changes
        all the schedules are mapped to objects that are compatible with the api
        incase of an error aborts the submission and denotes which schedule has an error*/
        after.submit = function() {
            /*tries to map the scheds to data shape that is api compatible 
            and aborts on error*/
            try {
                // trying to map the schedules as payload
                sched_payload = after.scheds.map(function(s) {
                    try {
                        return s.submit_data();
                    } catch (sched) {
                        // submit_data can throw error that is schedule which has it
                        throw sched
                    }
                })
                var payload = {
                        serial: after.serial,
                        scheds: sched_payload
                    }
                    // and here is where we send the payload 
                srvApi.patch_device_schedules(after.serial, payload).then(function(data) {
                    $rootScope.err = null;
                    console.log("Success! schedules have been saved");
                    console.log(data);
                    $route.reload();
                }, function(error) {
                    console.error("Error posting schedule changes to api");
                    console.error(error)
                    if (error.conflicts) {
                        error.upon_exit = function() {};
                        $scope.$broadcast('schedule-conflicts', error.conflicts);
                    } else {
                        error.upon_exit = function() {
                            $scope.$apply(function() {
                                $route.reload();
                            })
                        }
                    }
                    $rootScope.err = error;
                })
                console.log("Now ready to submit device details..");
                console.log(payload);
            } catch (e) {
                // any one schedule that has error will be caught here
                console.error("Error in schedule : " + e.title);
                console.error(e.err.txt);
            }

        }
    }
})
```
Before submitting the payload - the schedules that has been extended during the course editing on the viewmodel have to be stripped of all the flak and reduced to a bare minimum. `var payload = {serial: after.serial,scheds: sched_payload}` Is the data shape of the payload.


```html
<list-of-schedules list="dd.scheds" rmaps="dd.rmaps"></list-of-schedules>
```

```js
$scope.$watch("list", function(after, before) {
    // Once after the list is populated each of the schedule object gets a facelift 
    // from the view model perspective schedules are modeled different from how they are received from the api
    if (after !== null && after !== undefined) {
        after.forEach(function(sch, index) {
            schedule(sch, index, false);
        });
        if (after.length > 0) {
            // default selecting the first schedule 
            $scope.selcSchedule = $scope.list[0];
        }
        $scope.jsonData = JSON.stringify(after, null, 2)
    }
});
```
This watch sees over the list of schedules.

List of schedules is another directive that takes in the list of scheds from the device details.

```json
{
    "serial": "000000007920365b",
    "scheds": [
        {
            "on": "06:30 PM",
            "off": "06:30 AM",
            "ids": [
                {
                    "id": "IN1",
                    "text": "Floor1-12-13-8",
                    "sel": true,
                    "$$hashKey": "object:14"
                },
                {
                    "id": "IN2",
                    "text": "Porch-Floor4-5-7-9",
                    "sel": true,
                    "$$hashKey": "object:15"
                },
                {
                    "id": "IN3",
                    "text": "Basement",
                    "sel": true,
                    "$$hashKey": "object:16"
                },
                {
                    "id": "IN4",
                    "text": "Terrace",
                    "sel": true,
                    "$$hashKey": "object:17"
                }
            ],
            "primary": true,
            "title": "Primary: 0",
            "onTm": {
                "hr": "06",
                "mn": "30",
                "mr": "PM"
            },
            "offTm": {
                "hr": "06",
                "mn": "30",
                "mr": "AM"
            },
            "conflicts": false,
            "err": null,
            "$$hashKey": "object:10"
        },
        {
            "on": "04:30 PM",
            "off": "06:30 PM",
            "ids": [
                {
                    "id": "IN1",
                    "text": "Floor1-12-13-8",
                    "sel": false
                },
                {
                    "id": "IN2",
                    "text": "Porch-Floor4-5-7-9",
                    "sel": true
                },
                {
                    "id": "IN3",
                    "text": "Basement",
                    "sel": false
                },
                {
                    "id": "IN4",
                    "text": "Terrace",
                    "sel": false
                }
            ],
            "primary": false,
            "title": "Exception: 1",
            "onTm": {
                "hr": "04",
                "mn": "30",
                "mr": "PM"
            },
            "offTm": {
                "hr": "06",
                "mn": "30",
                "mr": "PM"
            },
            "conflicts": false,
            "err": null,
            "$$hashKey": "object:11"
        }
    ],
    "rmaps": [
        {
            "rid": "IN1",
            "defn": "Floor1-12-13-8"
        },
        {
            "rid": "IN2",
            "defn": "Porch-Floor4-5-7-9"
        },
        {
            "rid": "IN3",
            "defn": "Basement"
        },
        {
            "rid": "IN4",
            "defn": "Terrace"
        }
    ]
}
```