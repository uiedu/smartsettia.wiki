# Routes


## Home
* TYPE       URL                   METHOD   VIEW
* ---------- --------------------- -------- -------------
```
* GET	      /                         index
* GET	      /home                     index
* GET	      /about	                about
* GET	      /help	                help
```

## Authentication
```
* GET	      /login                    showLoginForm
* POST	      /login	                login
* GET	      /logout	                logout
* GET	      /register                 showRegistrationForm
* POST	      /register                 register
* GET         /password/reset/{token}   showResetForm
* POST        /password/reset           reset
* POST        /password/email           sendResetLinkEmail
```

## User
```
* GET	      /user                     index    users.index
* GET	      /user/create	        create   users.create
* POST	      /user	                store    users.store
* GET	      /user/{id}                show     users.show
* GET	      /user/{id}/edit           edit     users.edit
* PUT/PATCH   /user/{id}                update   users.update
* DELETE      /user/{id}                destroy  users.destroy
* PUT	      /user/{id}/restore        restore  users.restore
```

## Device
```
* GET	      /device                   index    device.index
* GET	      /device/create	        create   device.create
* POST	      /device	                store    device.store
* GET	      /device/{id}              show     device.show
* GET	      /device/{id}/edit         edit     device.edit
* PUT/PATCH   /device/{id}              update   device.update
* DELETE      /device/{id}              destroy  device.destroy
* PUT	      /device/{id}/restore      restore  device.restore
```

## Dashboard
```
* GET	      /dashboard                index        dashboard.index
* GET	      /dev_layout	        dev_layout   dashboard.create
```

## Activity Log
```
* GET	      /logs                     index    activity.index
```

## Sensor
```
* GET	      /sensor                   index    sensor.index
* GET	      /sensor/create	        create   sensor.create
* POST	      /sensor	                store    sensor.store
* GET	      /sensor/{id}              show     sensor.show
* GET	      /sensor/{id}/edit         edit     sensor.edit
* PUT/PATCH   /sensor/{id}              update   sensor.update
* DELETE      /sensor/{id}              destroy  sensor.destroy
```

## SensorData
```
* GET	      /sensordata               index    sensordata.index
* GET	      /sensordata/create        create   sensordata.create
* POST	      /sensordata	        store    sensordata.store
* GET	      /sensordata/{id}          show     sensordata.show
* GET	      /sensordata/{id}/edit     edit     sensordata.edit
* PUT/PATCH   /sensordata/{id}          update   sensordata.update
* DELETE      /sensordata/{id}          destroy  sensordata.destroy
```

## Image
```
* GET	      /image/device/{device_id} show    image.device
```

## Location
```
* GET	      /location                 index    location.index
* GET	      /location/create	        create   location.create
* POST	      /location	                store    location.store
* GET	      /location/{id}            show     location.show
* GET	      /location/{id}/edit       edit     location.edit
* PUT/PATCH   /location/{id}            update   location.update
* DELETE      /location/{id}            destroy  location.destroy
```

## Site
```
* GET	      /site                     index    site.index
* GET	      /site/create	        create   site.create
* POST	      /site	                store    site.store
* GET	      /site/{id}                show     site.show
* GET	      /site/{id}/edit           edit     site.edit
* PUT/PATCH   /site/{id}                update   site.update
* DELETE      /site/{id}                destroy  site.destroy
```

## Extras (WIP)
```
* GET	      /unit                     index
* GET	      /admin	                index
* GET	      /user-notifications       index
```