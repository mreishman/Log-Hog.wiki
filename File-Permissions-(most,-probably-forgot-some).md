Files that need write permission / to be written to

Almost Always:
```
core/php/settingsSaveAjax.php (Saving config file)
local/default (Location of config file, and theme files)
core/php/themeChangeLogic.php (upgrade theme files)
```

Only for setup:
```
setup/setupProcessFile.php (process of setup placeholder)
setup/updateSetupStatus.php (updating setup placeholder) 
```

Optional:
```
core/php/clearLog.php (clear log)
core/php/clearAllLogs.php (clear all logs)
core/php/deleteLog.php (delete log)
core/php/deleteAllArchiveLogs.php (delete all archive logs)
core/php/deleteArchiveLog.php (delete single archive log)
core/php/saveTmpVersionOfLog.php (save temporary version of log)
core/php/pollCheck.php (for log trim)
```

Updating either as git pull or within
```
core/php/upgradeScripts/ (upgrade scripts for config files)
core/php/settingsInstallUpdate/ (perform update actions)
```


Updating from within app:
```
settingsCheckForUpdateAjax.php (update check)
update/downloads/  (location of zips from updates)
```


