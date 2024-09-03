This is the list of files you would need to make a language pack for 21H2to7

# Windows 7 Files:
* DisplaySwitch.exe.mui
* mctres.dll.mui
* oobefldr.dll.mui
* osk.exe.mui
* pnidui.dll.mui
* Qutil.dll.mui
* shell7.dll.mui (Renamed Shell32.dll.mui)
* Utilman.exe.mui
* VAN.dll.mui
* wcnwiz.dll.mui
* WLanConn.dll.mui
* wlandlg.dll.mui
* wlanmm.dll.mui
* wlanpref.dll.mui
* wwanconn.dll.mui
* xwizards.dll.mui
* xwtpdui.dll.mui
* tabskb.dll.mui
* windeploy.exe.mui
* WinLGDep.dll.mui

# Windows 8.0 Files:
* SoundRecorder.exe.mui
* xpsrchvw.exe.mui

# Windows 8.1 Files:
* ActionCenter.dll.mui
* Display.dll.mui (Tweaked slightly. Compare the En-US version with the stock 8.1 display.dll.mui for the differences)
* wucltux.dll.mui
* devmgmt.msc
* diskmgmt.msc

# Windows 10 Version 1607 Files:
* authui.dll.mui

# Windows 10 Version 1703 Files:
* Magnification.dll.mui
* Magnify.exe.mui

# RES FILES:
* themecpl.dll.mui.res (From Windows 7 with the inclusion of string 34 and "Frost" having the ID changed from 116 to 117 and adding "Automatic" in ID 116)
* usercpl.dll.mui.res (From Windows 7)
* windows.storage.dll.mui (Take the strings from Windows 7's Shell32 with the only difference of "Quick Access" being "Favourites")
* Shell32.dll.mui (From Windows 10/7. Take Windows 10's String Table ID 4 and remove "SO" or the part after after "Build" and before "%s.%d" and ID 1914 by renaming String 30621. The rest of the strings are taken from Windows 7 except for String Table ID 2002 with the addition of Strings 32025-32027)
* themecpl7.dll.res (From Windows 7 with the same changes as themecpl.dll.mui.res)
* themeui7.dll.res (From Windows 7 with some strings removed and the inclusion of string  2015, 	"Windows 7 (Dark)")
* Explorer.exe.mui (From Windows 7)
* basebrd.dll.mui.res (From Windows 7)
* tipresx.dll.mui.res (From Windows 7)

