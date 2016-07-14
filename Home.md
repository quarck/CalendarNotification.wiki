## Common questions

#### Q1. Can I dismiss or snooze notification from notification panel without opening app? 

A1. Yes you can. There are two views for many notifications on Android: expanded and compact. Compact notification in case of this app would only show event basic details: title, time and location (if event has one), but Expanded view would also show "SNOOZE" and "DISMISS" buttons allowing you to act on the notification directly from notification panel. 

Android decides on its own on what particular view to use for particular notification based on total number of notifications currently active and many other parameters, so by default SNOOZE and DISMISS buttons could be not visible. But you can always manually "expand" app notification (and any other expandable Android notification), there are two standard Android gestures for that: 

* Swipe down on the notification with two fingers, as shown on this video: [Expanding notification using two finger gesture](https://youtu.be/3SnXXx6LBi8)

* Press and hold a little and then swipe down with one finger, as show on this video: [Expanding notification using one finger gesture](https://youtu.be/F7syjEvwXFc)

#### Q2. Sometimes app shows "SNOOZE" and "DISMISS" in the notification and sometimes it doesn't. Is it a bug? 

A2. Android automatically switches notification to compact views under certain conditions. You could always expand any particular notification manually to show these buttons - see Q1 for details. 

#### Q3. App just says no notifications to display, nothing is shown in the app window. How to turn it on? 

A3. Purpose of this app is to replace Calendar notifications with more advanced notifications with extended functionality like flexible snooze options, reminders, etc. So this app is not scanning Calendar for ongoing events, not displaying it on the main window since it was never a purpose of this app. On the main window app would only display fired calendar notifications - active and ones you've snoozed. If you don't have any such notifications - main window would be empty.

#### Q4. Can I use swipe gesture to dismiss notification, instead of using 'Dismiss' button? 

A4. Yes, you can un-select "Show 'Dismiss' button" option under Settings->Notifications and app would allow swiping event off to dismiss it. 

#### Q5. What's heads-up notification?

A5. These are small popups that are showing brief information about notification over the top of the current activity. This is only supported on Android 5 and above. 

#### Q6. I'm seeing notifications from both, Calendar Notifications Plus and original Calendar app. Can it be fixed? 

A6. It is normally doesn't happen, but could happen on some devices. The most appropriate way of doing that would be disabling notifications in your main calendar app: 

##### In the Gooogle Calendar:
Open Settings -> General -> Unselect "Notify on this device" 

##### In Samsung's S-Planner: 
Open Settings -> Notifications -> Set it to "Off"

##### In Android AOSP / CyanogenMod calendar: 
Open Settings -> General Settings -> Untick "Notifications"