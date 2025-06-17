**IBM Data Shift** provides various customizable configurations through custom user level settings.

The keys for these customizable settings are:

* **skipMDMCheck**
    * **Description**: defines whether or not to check the device's management state and if it's enrolled in a recognised environment. More information o how to define "recognised environments" [here](https://github.com/IBM/mac-ibm-migration-tool/wiki/Setup-MDM-Check-and-Inventory-Update-Step). 
    * **Possible values**: `true` / `false` 
    * **Default Value**: `false`.
* **skipAppleIDCheck** 
    * **Description**: determines whether or not to display the post-migration phase for Apple ID login verification. 
    * **Possible values**: `true` / `false` 
    * **Default Value**: `false`.
* **skipJamfRecon** 
    * **Description**: specifies whether or not to perform an inventory update to Jamf Pro. 
    * **Possible values**: `true` / `false` 
    * **Default Value**: `false`.
* **jamfReconMethod** (Mandatory if `skipJamfRecon` is set to `false`)
    * **Description**: specifies what method to use to run the Jamf inventory update.
    * **Possible values**: 
        * `direct` -> The app runs `sudo jamf recon` command. The app will ask for the user Mac password.
        * `selfServicePolicy` -> Run a self service policy using deeplinks. The policy takes care of running the recon. The app track the recon in background. (More information on how to define the correct policy id [here](https://github.com/IBM/mac-ibm-migration-tool/wiki/Setup-MDM-Check-and-Inventory-Update-Step))
    * **Default Value**: `selfServicePolicy`
* **duplicateFilesHandlingPolicy** 
    * **Description**: defines how to handle duplicate files on the target device. 
    * **Possible values**: 
        * `ignore` -> Doesn’t save the old file on the destination device.
        * `move` -> Move the file already available on the destination device to a backup folder on the Desktop called “Migration.Backup”
        * `overwrite` -> Overwrite the file already available on the destination device
    * **Default Value**: `overwrite`.
* **excludedPathsList** 
    * **Description**: represents a list of paths that need to be excluded from the migration scope. Use `$HOMEFOLDER` tag as the base path for the user folder and `$APPFOLDER` tag as the base path for the Applications folder. By default, if the tag is missing, `$HOMEFOLDER` is automatically applied by the app.
    * **Possible values**: `[ String ]` (Array of String values)
    * **Default Value**: set in the `AppContext.swift` file in the `defaultUrlExclusionList` variable.
    * **Example**: `["$HOMEFOLDER/Documents/SomeFile", "$APPFOLDER/SomeApp.app", "Desktop/SomeFolder"]`
* **allowedPathsList** 
    * **Description**: represents a list of paths that need to be explicitly included in the migration scope. Use `$HOMEFOLDER` tag as the base path for the user folder and `$APPFOLDER` tag as the base path for the Applications folder. By default, if the tag is missing, `$HOMEFOLDER` is automatically applied by the app.
    * **Possible values**: `[ String ]` (Array of String values)
    * **Default Value**: set in the `AppContext.swift` file in the `defaultExplicitAllowList` variable.
    * **Example**: `["$HOMEFOLDER/Documents/SomeFile", "$APPFOLDER/SomeApp.app", "Desktop/SomeFolder"]`
* **excludedFileExtensions** 
    * **Description**: represent a list of file extensions that needs to be ignored and so excluded from the migration.
    * **Possible values**: `[ String ]` (Array of String values)
    * **Default Value**: set in the `AppContext.swift` file in the `defaultExcludedFileExtensions` variable.
* **mdmEnvironments** 
    * **Description**: array of "environment" objects used by the app to recognize the machine's MDM environment.
    * **Possible values**: array of dictionaries, each with the following strucure
      ```
      { 
         name : String (required), 
         serverURL : String (required),
         reconPolicyID : String (optional, required if "jamfReconMethod" is set to "false" and "jamfReconMethod" is set to "selfServicePolicy")
      }
      ```
    * **Default Value**: set in the `AppContext.swift` file in the `fallbackMdmEnvironments` variable.
* **storePath** 
    * **Description**: the path to the Jamf self service.
    * **Possible values**: `String`
    * **Example**: `/Applications/SelfService.app`
    * **Default Value**: value of the `self_service_app_path` set in the `com.jamfsoftware.jamf` domain, if available. Alternatively, the value set in the `AppContext.swift` file in the `fallbackStorePath` variable.
* **networkServiceIdentifier** 
    * **Description**: the advertised bonjour service identifier.
    * **Possible values**: `String`
    * **Example**: `_migrator`
    * **Default Value**: set in the `AppContext.swift` file in the `fallbackNetworkServiceIdentifier` variable.
* **backupPath** 
    * **Description**: the user relative path to the migration backup folder. This folder is used to store the duplicate files found on the new device if the `duplicateFilesHandlingPolicy` value is set to `move`.
    * **Possible values**: `String`
    * **Default Value**: `/Desktop/Migration.Backup` or the value set in the `AppContext.swift` file in the `fallbackBackupPath` variable if defined.
* **orgName** 
    * **Description**: the Organization's name used within the text showed in the UI.
    * **Possible values**: `String`
    * **Example**: `Mac@IBM`
    * **Default Value**: set in the `AppContext.swift` file in the `fallbackOrgName` variable.
* **enrollmentRedirectionLink** 
    * **Description**: the link where the app redirects the user if `skipMDMCheck` is set to `false` and no recognized MDM environment are found on the device.
    * **Possible values**: `String`
    * **Example**: `https://www.someorg.com/enrolldoc`
    * **Default Value**: set in the `AppContext.swift` file in the `enrollmentRedirectionLink` variable.

To configure these settings via a configuration profile, simply define the values as shown in the following schema:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>skipMDMCheck</key>
    <false/>
    <key>skipAppleIDCheck</key>
    <false/>
    <key>skipJamfRecon</key>
    <false/>
    <key>jamfReconMethod</key>
    <string>selfServicePolicy</string>    
    <key>duplicateFilesHandlingPolicy</key>
    <string>overwrite</string>
    <key>excludedPathsList</key>
    <array>
        <string>$HOMEFOLDER/some/path/1</string>
        <string>$APPFOLDER/some/path/2</string>
        <string>some/path/3</string>
        <string>some/path/4</string>
    </array>
    <key>allowedPathsList</key>
    <array>
        <string>$HOMEFOLDER/some/path/1</string>
        <string>$APPFOLDER/some/path/2</string>
        <string>some/path/3</string>
        <string>some/path/4</string>
    </array>
    <key>excludedFileExtensions</key>
    <array>
        <string>pdf</string>
        <string>png</string>
    </array>
    <key>mdmEnvironments</key>
    <array>
        <dict>
            <key>name</key>
            <string>Production</string>
            <key>serverURL</key>
            <string>https://some.server.url</string>
            <key>reconPolicyID</key>
            <string>000</string>
        </dict>
        <dict>
            <key>name</key>
            <string>QA</string>
            <key>serverURL</key>
            <string>https://some.server.url</string>
            <key>reconPolicyID</key>
            <string>000</string>
        </dict>
    </array>
    <key>storePath</key>
    <string>/Applications/SelfService.app</string>
    <key>networkServiceIdentifier</key>
    <string>_migrator_</string>
    <key>backupPath</key>
    <string>/Desktop/Migration.Backup</string>
    <key>orgName</key>
    <string>SomeOrg</string>
    <key>enrollmentRedirectionLink</key>
    <string>https://www.some.org.enroll/doc</string>
</dict>
</plist>
```

Afterward, you will need to create a new configuration profile in Jamf Pro (if one has not already been created for configuring PPPC values) and define a new "Application & Custom Settings" payload as shown below:

<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/dev/images/Custom_Settings.png" alt="SystemAlert example" width="80%">