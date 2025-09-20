i will briefly explain how the code works here

the scripts main purpose is to restart the games automatically after the set match time using keyboard inputs through the Windows API using pywin32 module. the reason i wrote this version in a single file was purely because it was easier for newbies to setup and run as i have not compiled it and never properly released it on github. this version is a temporary release, a complete rewrite with better code organization and actual compiled releases is under development (sort of)

## under the hood
every element in the gui has a description if you hover over them!

### main components
- **class Timer**: manages timed farming sessions, including starting, stopping, and rate limit cooldowns
- **class KeyListener**: lets you easily set custom keybinds in the script
- **class KeySequence**: handles keyboard inputs to navigate game menu and perform other actions
- **gui**: interface made in DearPyGui for configuring and adjusting parameters in the script

### functionality
- **match restarting**: restarts matches after the set match time value
- **exp and games tracking**: a simple tracking status with total matches played and exp gained while monitoring rate limits.
- **hide window**: hides the brawlhalla window..
- **launch game**

for more information about the gui, please see the page

## known issues
- not leaving game properly (try default +fix mode or enter key mode)
- is in mallhalla or other gamemodes sometimes (connection timed out error in brawl usually the culprit, also depends on what menu option is focused at the time of error)

## planned in rewrite
[] cleaner and more optimized codebase
[] precompiled releases for easier installation
[] enhanced game automation consistency and more features

