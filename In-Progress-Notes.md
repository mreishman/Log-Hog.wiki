Below are the notes for the current versions of Log-Hog that are in progress. 


## 8.4

<ul>
<li>
Features
<ul>
<li>
Removed Addons
</li>
<li>
Settings
<ul>
<li>
Added example log in settings to see style changes in real time for main style changes
</li>
<li>
Added example timestamp in settings to see style changes in real time for log date text format settings
</li>
<li>
Added option to bold timestamps in logs
</li>
<li>
Added option to change right padding of timestamps in logs
</li>
<li>
Added right click links to about page to match settings
</li>
<li>
Added global ip whitelist setting
</li>
</ul>
</li>
</ul>
</li>
<li>
Bug Fixes
<ul>
<li>
Log Formatting
<ul>
<li>
Fixed timestamp bug with magento 2.4 default logs having nanoseconds and timezone modifier
</li>
<li>
Fixed style bug where log line padding had a minimum height of 2
</li>
<li>
Fixed style bug where timestamp padding was not being applied on lower resolutions below the breakpoint
</li>
<li>
Fixed bug with 12 hour format in timestamp custom formatting
</li>
<li>
Fixed bug where if date text format was disabled it would return undefined
</li>
<li>
Fixed bug where blank links in report would be incorrectly formatted
</li>
<li>
Fixed a bug where timestamps would be grouped pre-format making it look like it was not working. Added setting to use old logic if prefered
</li>
</ul>
<li>
Proper warning message for if not enough space to install update
</li>
<li>
Fixed bug with global config update logic
</li>
<li>
Fixed a bug where closing out of full screen menu would not close out of currently open menu for next re open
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