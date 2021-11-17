1. Download CoinGreen windows-binaries.zip at https://github.com/coin-green/coingreen/releases/tag/v2.0.0.6
2. Extract files to any appropriate folder
3. Start _coingreen-gui.exe_
4. Upon the first startup the application will ask for CoinGreen data folder.  Select something that you consider reasonably safe from accident deletion.
5. Go to _Help/Debug window/Console_ and execute the following commands:
```
* addnode 18.185.53.200:34558 add 
* addnode 3.227.12.32:34558 add
* addnode 35.183.50.52:34558 add
```
6. Now your cliant app is connected to CoinGreen network. Upon the next launch previous configuration will be loaded and reused automatically

_coingreen-cli.exe_ and _coingreen-tx_ are bitcoin command-line utilities adopted for coingreen
You may find relevant help and manuals elesewhere.
Command-line functions are also available from the GUI if you select _Help/Debug window_ menu item and then follow to console tab.