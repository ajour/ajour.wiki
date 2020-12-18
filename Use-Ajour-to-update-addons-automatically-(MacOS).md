This guide will show you how to automatically update your addons with the use of `crontab`, which is installed on MacOS by default.

## Prerequisites
Before using this approach you must have launched Ajour at least once and pointed it to your WoW directory.

## Steps
1. Open `Terminal.app` (found in /Applications/Utilities/Terminal.app)
2. Enter `crontab -e` and press enter
3. Press `i` (to enter insert mode) and input:
```sh
0 */3 * * * /Applications/Ajour.app/Contents/MacOS/ajour update
```
4. Press `esc` to exit input mode, then press `:wq` and press enter to save and exit.

## Notes

The above assumes `Ajour.app` is placed in `/Applications/`, and `0 */3 * * *` means `every 3rd hour`.  
To adjust the time, I recommend using this [page](https://crontab.guru/#0_*/3_*_*_*).