### 4.1 Betas

Update issue for betas 4.1, run `installUpdates('');` after a check for udpate to trigger update (or refresh page) (4.1.1 beta version is re-download of 4.1 with fix, 4.1.2 beta version is same as 4.1.1 regular)



### Scroll on load for first log, fixed in 3.5

patch if not on that (in the afterPollFunctionComplete at the end of the if(firstLoad)  



			var windows = Object.keys(logDisplayArray);
			var lengthOfWindows = windows.length;
			for(var i = 0; i < lengthOfWindows; i++)
			{
				if(logDisplayArray[i] !== null)
				{
					var logsCheck = Object.keys(logs);
					var lengthOfLogsCheck = logsCheck.length;
					for(var j = 0; j < lengthOfLogsCheck; j++)
					{
						if(logDisplayArray[i] === logsCheck[j])
						{
							document.getElementById("log"+i+"Td").scrollTop = $("#log"+i).outerHeight();
						}
					}
				}
			}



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