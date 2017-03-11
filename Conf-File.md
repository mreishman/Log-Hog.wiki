The Conf file includes settings for Log-Hog (which in version 2 will be updated in the settings tab within log-hog)

The Conf file settings include:

* SliceSize [Default 500] - Number of lines pulled from the log file
* PollingRate [Default 500] - Number of ms in between each log refresh
* pausePoll [Default false] - On page load, if poll refresh is paused by default or not
* pauseOnNotFocus [Default true] - On page load, if on page lose focus - refresh is paused. 
* autoCheckUpdate [Default true] - Checks for update once per day.
* developmentTabEnabled [Default false] - just for dev purposes.
* enableDevBranchDownload [Default false] - for testing purposes, testing out installing of new updates.
* watchList [Default array()] - What files are being loaded / checked each refresh