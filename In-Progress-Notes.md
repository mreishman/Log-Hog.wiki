Below are notes for the current versions of Log-Hog that are in progress. 



## 6.1


<ul>
<li>
Features
<ul>
<li>
New notification system
<ul>
<li>
Notification screen is now full screen
</li>
<li>
Condensed the main menu bar by moving notification counter inside badge and over main menu icon
</li>
<li>
Clicking on notification badge opens notification panel (right click for shortcut for clear all notifications)
</li>
<li>
Option to hide notification page on main menu (hidden by default)
</li>
<li>
Added view status (read / unread notifications)
</li>
<li>
Option to only show notification count for unread messages (true by default)
</li>
<li>
Separated notifications into groups (read / unread)
</li>
<li>
Added notification previews (shows part of log added in notification)
</li>
<li>
Added inline notification alerts (with actions to view / close)
</li>
</ul>
</li>
<li>
Added view button for locally installed addons on addon page 
</li>
<li>
More changes to experimental feature log formatting (For version 7.0)
</li>
<li>
Added option for clear all logs action to also clear data from oneLog
</li>
</ul>
</li>
<li>
Bug Fixes
<ul>
<li>
Notifications now show proper log name (same as log tab) instead of just short name
</li>
<li>
Added message to updater image if not loading
</li>
<li>
Added logic for deleting old files from past updates
</li>
<li>
Passes through try catch exception on poll errors in response
</li>
<li>
Fixed some display issues with images on whats new page
</li>
<li>
Onelog references are now hidden on settings page and index settings bar when disabled
</li>
<li>
Fixed bug with restore and trying to run updates
</li>
<li>
One log opening logs now checks if already visible
</li>
</ul>
</li>
</ul>

## 6.2


<ul>
<li>
Features
<ul>
<li>
Moved filters to sidebar, cleaning up look of header menu
</li>
<li>
Added options for open locations when clicking on logs in oneLog
</li>
<li>
Added options to disable filters
</li>
<li>
Added right click menu to addons (to either open in new window, or iframe)
</li>
<li>
Addons now open in new tab (with view button, or if iframe is disabled)
</li>
<li>
Added oneLog style options
</li>
<li>
Hides save button if no changes detected (can be turned off in settings)
</li>
<li>
Added right click to log tabs to clear alert for specific log
</li>
</ul>
</li>
<li>
Bug Fixes
<ul>
<li>
Fixes some right click issues with group name in log tab
</li>
</ul>
</li>
</ul>


# 7.0

<ul>
<li>
Features
<ul>
<li>
Added new log formatting options:
<ul>
<li>
Log format separates time and content into two columns
<ul>
<li>
Option to enable / disable
</li>
<li>
Format all log times into standard format (with custom options for timestamps)
</li>
</ul>
</li>
<li>
Message formatting
<ul>
<li>
Auto formats json encoded log content into table display
</li>
<li>
PHP info messages formated in table display
</li>
</ul>
</li>
<li>
Linked Files
<ul>
<li>
When files are referenced in logs, a snippet of that file is displayed below
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
Bug Fixes
<ul>
<li>
...
</li>
</ul>
</li>
</ul>



# Template 


<ul>
<li>
Features
<ul>
<li>
...
</li>
</ul>
</li>
<li>
Bug Fixes
<ul>
<li>
...
</li>
</ul>
</li>
</ul>