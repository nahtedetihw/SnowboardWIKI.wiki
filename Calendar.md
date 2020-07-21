## Let's get started.

Calendar background will be placed in **CustomTheme.theme/IconBundles**

**Note:** The recommended size for the Calendar icon background is **180x180** however you can use bigger resolutions and snowboard will re-scale them.

> com.apple.mobilecal-large.png


### Info.plist

The Date and Day have to be themed inside the **info.plist**

The info.plist file needs to be placed inside **CustomTheme.theme**

CalendarIconDateSettings
* This edits the number of the day

CalenderIconDaySettings
* This edits the name of the day


```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>ThemeType</key>
	<string>Icons</string>
	<key>PackageName</key>
	<string>CustomTheme</string>
	<key>CalendarIconDateSettings</key>
	<dict>
		<key>FontName</key>
		<string>HelveticaNeue-CondensedBold</string>
		<key>FontSize</key>
		<integer>23</integer>
		<key>ShadowBlurRadius</key>
		<integer>0</integer>
		<key>ShadowColor</key>
		<string>#444444</string>
		<key>ShadowXoffset</key>
		<real>0</real>
		<key>ShadowYoffset</key>
		<real>0</real>
		<key>TextColor</key>
		<string>#FF34D56</string>
		<key>TextXoffset</key>
		<integer>0</integer>
		<key>TextYoffset</key>
		<integer>8</integer>
	</dict>
	<key>CalendarIconDaySettings</key>
	<dict>
		<key>FontSize</key>
		<integer>0</integer>
		<key>ShadowBlurRadius</key>
		<integer>0</integer>
		<key>ShadowColor</key>
		<string>#444444</string>
		<key>ShadowXoffset</key>
		<real>0</real>
		<key>ShadowYoffset</key>
		<real>0</real>
		<key>TextColor</key>
		<string>#000000</string>
		<key>TextXoffset</key>
		<integer>0</integer>
		<key>TextYoffset</key>
		<integer>8</integer>
	</dict>
</dict>
</plist>
```


---

![CalendarIcon](https://i.ibb.co/7r0Rr3Y/IMG-0263.png)