### Possible setup error in 2.3.5 (Fixed in 2.3.5b):

> Warning: require_once(../../../local/default/conf/config.php): failed to open stream: No such file or directory in /Applications/XAMPP/xamppfiles/htdocs/Log-Hog/core/php/template/upgradeLayout.php on line 18

> Fatal error: require_once(): Failed opening required '../../../local/default/conf/config.php' (include_path='.:/Applications/XAMPP/xamppfiles/lib/php') in /Applications/XAMPP/xamppfiles/htdocs/Log-Hog/core/php/template/upgradeLayout.php on line 18

### Solution:

1. Copy core/conf/config.php to local/default/conf/config.php
2. rename $defaultConfig to $config