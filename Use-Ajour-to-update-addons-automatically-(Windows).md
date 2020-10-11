This guide will show you how to use Windows' built-in `Task Scheduler` to automatically launch `Ajour` and update your WoW addons every time you log on to your Windows PC.

## Prerequisites
Before using this approach you must have launched Ajour at least once and pointed it to your WoW directory.

## Steps
1. Press the `Windows` key.
2. Type `Task Scheduler` and press enter.
3. Select action `Create Basic Task...`.
4. Enter a name for the task. E.g. `Update WoW addons` and press `Next >`.
5. For the `Trigger`, select `When I log on` (or anything that you would prefer) and press `Next >`.
6. For the `Action`, select `Start a program` and press `Next >`.
7. Configure the `Action` by browsing to the location of the `ajour.exe` executable. We recommend placing it here %appdata%\ajour\ajour.exe. In the `Add arguments (optional)` field, type `update` and then press `Next >`.
8. Press `Finish`.

And you're good to go! 

**NB:** If you want to test it out, you can trigger the task manually by right-clicking it in the list and selecting `Run`. The task should switch to status `Running`and then `Ready` again after a few seconds. The run result should say `0x0` meaning there were no errors. You will need to click `Refresh` to see the status changes.