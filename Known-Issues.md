### Possible setup error in 3.0 / 3.1 Beta 4 / 3.2 Alpha 4 (Fixed in 3.1 Beta 5 / 3.2 Beta)

> Javascript errors when adding / removing lines in watchlist

<b> ~Solution: </b>

Edit after setup, in settings > main > watchlist


### Possible setup error in 2.3.5 (Fixed in v2.3e):

> Warning: require_once(../../../local/default/conf/config.php): failed to open stream: No such file or directory in /Applications/XAMPP/xamppfiles/htdocs/Log-Hog/core/php/template/upgradeLayout.php on line 18

> Fatal error: require_once(): Failed opening required '../../../local/default/conf/config.php' (include_path='.:/Applications/XAMPP/xamppfiles/lib/php') in /Applications/XAMPP/xamppfiles/htdocs/Log-Hog/core/php/template/upgradeLayout.php on line 18

<b> Solution: </b>

1. Copy core/conf/config.php to local/default/conf/config.php
2. rename $defaultConfig to $config