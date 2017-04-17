The Conf file includes settings for Log-Hog (which in version 2 will be updated in the settings tab within log-hog)

The Conf file settings include:

* SliceSize [Default 500] - Number of lines pulled from the log file
* PollingRate [Default 500] - Number of ms in between each log refresh
* pausePoll [Default false] - On page load, if poll refresh is paused by default or not
* pauseOnNotFocus [Default true] - On page load, if on page lose focus - refresh is paused. 
* autoCheckUpdate [Default true] - Checks for update once per day.
* developmentTabEnabled [Default false] - just for dev purposes.
* enableDevBranchDownload [Default false] - for testing purposes, testing out installing of new updates.
* enableSystemPrefShellOrPhp [Default false] - exp setting to force use of php over shell OR shell over php
* expSettingsAvail [Default true] - if exp setting are available, depends on if they are
* truncateLogButtonAll [Default true] - option for main page if truncate button is all or just current log
* popupSettings [Default all] - setting for if popup warning are viewable
* flashTitleUpdateLog [Default false] - if title flashes on update
* popupSettingsCustom [Default array()] - array of popup triggers, true or false if causes popup
* watchList [Default array()] - What files are being loaded / checked each refresh