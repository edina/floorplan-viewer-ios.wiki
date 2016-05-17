####  Configuration files

file areas_config.plist

structure
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>areas</key>
    
	<array>
		<dict>
			<key>title</key>
			<string>Welcome to the Main Library</string>
			<key>description</key>
			<string>Largest library on campus</string>
			<key>image</key>
			<string>welcome_to_the_main_library_crop.png</string>
			<key>location</key>
			<string>1650,2000</string>
            <key>minorBeaconId</key>
            <string>60514</string>
            <key>video</key>
            <string>welcome_to_the_main_library</string>
		</dict>
        <dict>..
```
The two main properties are <key>minorBeaconId</key> this is where you set the estimote beacon id.

The beacon id can be found using the [https://itunes.apple.com/gb/app/estimote/id686915066?mt=8](https://itunes.apple.com/gb/app/estimote/id686915066?mt=8) app

The other is <key>location</key> the relative position where the beacon is placed in pixels on the map.


