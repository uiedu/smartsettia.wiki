## Overview:  
[Edit Device Page](#edit-device-page)  
## How To:  
[Edit a Device's Schedule](#edit-a-devices-schedule)    
[View the Activity Logs](#view-the-activity-logs)  
[Edit a User's Role](#edit-a-users-role)    
[Go to Manage Devices](#go-to-manage-devices)  
[Go to Manage Locations](#go-to-manage-locations)  
[Go to Manage Sites](#go-to-manage-sites)  
[Go to Manage Users](#go-to-manage-users)  

# Overview:  
## Edit Device Page  
The edit device page gives you access to all the details pertaining to a specific device. You are able to edit parameters ranging from the devices name to its update rates.  
[[/images/manage/devices/edit.jpg|Device edit image]]  
 
### Edit Device Page Explained  
#### Name:  
The first parameter you can edit is the devices name. A device name can only contain letters, numbers, underscores, dashes, spaces, periods and it must start with a letter or number.  
[[/images/manage/devices/edit_name.jpg]]  

#### Site and Location:  
The site and location are explained in the user's guide specifically in [the dashboard page overview](https://github.com/uidaho/smartsettia/wiki/Website:-User's-Guide#the-dashboard-page). Changing the site or location will move the device to be contained within the new selection.  
[[/images/manage/devices/edit_site_location.jpg]]  

#### Open Time and Close Time:  
The open time is the time the device should open the covering system and the close time is the time the device should close the covering system.  
[[/images/manage/devices/edit_times.jpg]]  

#### Update Rate, Image Rate, and Sensor Rate:  
The server only allows sixty communications/connections per minute per device to prevent denial of service (DOS) attacks. So the three communications types device update, image update, and sensor update must not pass sixty updates per minute.  

#### Update Rate:  
The update rate is the interval the device posts and gets configuration data in seconds. The data ranges from open and close times to current commands like open and close.  
[[/images/manage/devices/edit_update.jpg]]  

#### Image Rate:  
The image rate is the interval in which the device sends images to the server in seconds.  
[[/images/manage/devices/edit_image.jpg]]  

#### Sensor Rate:  
The sensor rate is the interval in which the device sends sensor data to the server in seconds.  
[[/images/manage/devices/edit_sensor.jpg]]  

# How To:  
## Edit a Device's Schedule:  
### To edit a specific device's schedule:  
1a) [Go to Edit Device using the Dashboard](#go-to-edit-device-using-the-dashboard)  
Or  
1b) [Go to Edit Device using the Manage Menu](#go-to-edit-device-using-the-manage-menu)  
2) Edit the `Open Time` input field with the time you want the device to open at  
[[/images/manage/devices/open_time.jpg]]  
3) Edit the `Close Time` input field with the time you want the device to close at  
[[/images/manage/devices/close_time.jpg]]  
4) Click the `Save` button  
[[/images/manage/devices/save.jpg|Device edit image]]  

## View the Activity Logs:  
### To view the activity logs:  
1a) Go to www.smartsettia.com/logs  
Or  
1b) While on www.smartsettia.com click the `Manage` dropdown button on the navigation bar located on the top right of your screen  
[[/images/manage/nav_bar.jpg]]  
2) Click the `Logs` button on the dropdown menu  
[[/images/manage/logs/dropdown_logs.jpg]]  
3) You will now be on the Activity Log page  
[[/images/manage/logs/overview.jpg]]  

## Edit a User's Role:  
### To edit a user's role:  
1) [Go to Manage Users](#go-to-manage-users)  
2) Click the `Edit` button located in the actions column  
[[/images/manage/users/overview_edit.jpg]]  
3) You are now on the edit user page  
[[/images/manage/users/edit.jpg]]  
4) Edit the `User Role` dropdown field with the role you want the user to have  
[[/images/manage/users/role.jpg]]  
5) Click the `Save` button  
[[/images/manage/devices/save.jpg]]  

## Go to Manage Devices:  
### To manage your connected devices:  
1a) Go to www.smartsettia.com/device  
Or  
1b) While on www.smartsettia.com click the `Manage` dropdown button on the navigation bar located on the top right of your screen  
[[/images/manage/nav_bar.jpg|Manage button image]]  
2) Click the `Devices` button on the dropdown menu  
[[/images/manage/devices/dropdown_devices.jpg|Manage dropdown image]]  
3) You will now be on the Manage Devices page  
[[/images/manage/devices/overview.jpg|Manage devices image]]  

## Go to Manage Locations:  
### To manage your locations:  
1a) Go to www.smartsettia.com/location  
Or  
1b) While on www.smartsettia.com click the `Manage` dropdown button on the navigation bar located on the top right of your screen  
[[/images/manage/nav_bar.jpg]]  
2) Click the `Locations` button on the dropdown menu  
[[/images/manage/locations/dropdown_locations.jpg]]  
3) You will now be on the Manage Locations page  
[[/images/manage/locations/overview.jpg]]  

## Go to Manage Sites:  
### To manage your sites:  
1a) Go to www.smartsettia.com/site  
Or  
1b) While on www.smartsettia.com click the `Manage` dropdown button on the navigation bar located on the top right of your screen  
[[/images/manage/nav_bar.jpg]]  
2) Click the `Sites` button on the dropdown menu  
[[/images/manage/sites/dropdown_sites.jpg]]  
3) You will now be on the Manage Sites page  
[[/images/manage/sites/overview.jpg]]  

## Go to Manage Users:  
### To manage your users:  
1a) Go to www.smartsettia.com/user  
Or  
1b) While on www.smartsettia.com click the `Manage` dropdown button on the navigation bar located on the top right of your screen  
[[/images/manage/nav_bar.jpg]]  
2) Click the `Users` button on the dropdown menu  
[[/images/manage/users/dropdown_users.jpg]]  
3) You will now be on the Manage Users page  
[[/images/manage/users/overview.jpg]]  

## Go to Edit Device using the Dashboard:  
### To edit a specific device on the Dashboard page:  
1a) Go to www.smartsettia.com/dashboard  
Or  
1b) While on www.smartsettia.com click the `Dashboard` button on the navigation bar located on the top right of your screen  
[[/images/dashboard/nav_bar.jpg|Dahsboard button image]]  
2) Click on the `Edit` button to the right of the specific device you want to edit   
[[/images/dashboard/controls_edit.jpg|Dahsboard edit button image]]  
3) You are now on the edit device modal  
[[/images/dashboard/edit_modal.jpg|Device edit image]]  

## Go to Edit Device using the Manage Menu:  
### To edit a specific device on the Manage Devices page:  
1) Follow [Go to Manage Devices](#go-to-manage-devices)  
2) Click on the specific device’s name you want to edit  
[[/images/manage/devices/select_name.jpg|Device edit button image]]  
3) Scroll down beneath the detailed device info and click the orange edit device button  
[[/images/manage/devices/panel_edit.jpg]]  
4) You are now on the edit device page  
[[/images/manage/devices/edit.jpg|Device edit image]]  
