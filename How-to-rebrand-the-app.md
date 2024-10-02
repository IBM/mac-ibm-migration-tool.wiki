### Changing the application name and bundle identifier
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Rebranding/rebranding-1.png" width="80%">

1. To change application name open the project in Xcode, in Project Navigator select "migrator" and double click on the target name (nr. 1 on picture above).  
2. Then change bundle identifier (nr. 2 on picture above).

### Changing project copyright string
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Rebranding/rebranding-6.png" width="80%">

1. To change application name open the project in Xcode, in Project Navigator select "migrator".
2. Click on the tab "Info" and then modify the "Copyright (human-readable)" value.

### Changing org name references in AppContext.swift class
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Rebranding/rebranding-2.png" width="80%">

This is the organisation/team name used in some of the app dialogs.

### Changing application icons
There are two kinds of icons in this application. App icons - used as an application icons by macOS, and `icon` used as an icon on the different pages.  
To change the App Icon, in Project Navigator select and right click folder `Shared/Resources -> Assets.xcassets`. Choose option `Show in Finder` as per screenshot below  

<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Rebranding/rebranding-3.png" width="80%">

Inside Finder you will see all the icons used by the app.

1. To change app icon, replace all `PNG` files inside `AppIcon.appiconset` folder, with your custom icon files. The file names and resolution **must be exactly same** as the original files. For example file `16x16@2x.png` must be named `16x16@2x.png` and must have resolution 32x32 pixels.
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Rebranding/rebranding-4.png" width="80%">

2. To change the default pop-up icon, in Project Navigator select `Notification Agent Popups -> Assets.xcassets`, select `icon` asset and replace the file inside with a simple drag and drop of the new one. For best result we recommend using a .pdf file.
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Rebranding/rebranding-5.png" width="80%">