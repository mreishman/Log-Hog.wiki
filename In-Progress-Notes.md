Below are notes for the current versions of Log-Hog that are in progress. 


### 5.1.2

<ul>
<li>
Bug Fixes
<ul>
<li>
Added clear selection from log layout for individual files
</li>
<li>
Fixed bug after initial save where it would only show no log selected message before initial save
</li>
<li>
Fixed bug with double border height on index page for menu
</li>
<li>
Added out of counter for upgrade scripts in updater
</li>
<li>
Changed minimum save verification number to 1 (previously was 0, but code will always make 1 check)
</li>
<li>
Fixed issue with sidebar background colors not extending
</li>
<li>
Fixed issues with spacing on log rows in chrome
</li>
<li>
Fixed bug with scroll of sidebar for logs for small screens (height)
</li>
<li>
Added option on error page to reset update progress files back to default
</li>
<li>
For some early update failures (Download, extract), Log-Hog will automatically try to revert changes made in the update process
</li>
<li>
Updated loading message for files that are not readable and return file size of NaN
</li>
<li>
Bugfix for log menu if not in top mode
</li>
<li>
Added unselect log to First Log select
</li>
<li>
Fixed bug with conflicting pre selected logs in multilog and initial log select
</li>
</ul>
</li>
</ul>





## 5.2

<ul>
<li>
Features
<ul>
<li>
Cleaned up look of top bar by merging group settings and filter settings together
</li>
<li>
Moved themes page to main menu
</li>
<li>
Customize folder color schemes, add and edit new color schemes for files and folders 
</li>
<li>
Save current layout as on load layout from index page
</li>
</ul>
</li>
<li>
Bug Fixes
<ul>
<li>
Merged update / update notice icons together for somewhat cleaner look
</li>
<li>
Better support for smaller resolution screens in full screen menu
</li>
<li>
Changed loading method for javascript, adding in better error detection
</li>
<li>
More images now loaded on-demand (less images in initial load, of which some were not needed - determined by custom settings)
</li>
<li>
Small style changes to updater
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