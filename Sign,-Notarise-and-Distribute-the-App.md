In order to distribute the app you need to:
* Change the app bundle identifier;
* Archive it;
* Sign it;
* Send it to the Apple notarization service;
* Export it for distribution.

The process has been made really easy and fast from Apple using Xcode.  
Let's see in detail how it looks like.

## What you need?
* **Apple ID** enrolled in your company's **Apple Developer Enterprise Program**;
* Latest **Xcode** (available on the [App Store](https://apps.apple.com/sk/app/xcode/id497799835?mt=12));
* Your team **Developer ID Application** certificate installed in your Keychain.  

## The steps
1. The first mandatory task is to [follow the steps](https://github.com/IBM/mac-ibm-migration-tool/wiki/How-to-rebrand-the-app) to rebrand the app if you haven't done it already.
2. Once you're ready to distribute the app the first thing to do is to Archive it: go on "**Product**" -> "**Archive**"
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Distribution/sign-notarize-1.png" width="80%">

3. It will take a while but at the end you'll se the **Organiser** window with the archives list for your app. Select the latest one and then hit "**Distribute App**".
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Distribution/sign-notarize-2.png" width="80%">

4. Chose **Direct Distribution**.
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Distribution/sign-notarize-3.png" width="80%">

5. Hit "**Distribute**" and wait until it finish.

6. Now it's time to wait until the Apple notarisation service doesn't do all the needed checks. At the end of this process the archive in the organiser window should present the "**Ready to distribute**" status.

7. Last hit "**Export Notarized App**" to save the signed and notarised app locally. It is now ready to be distributed!
<img src="https://github.com/IBM/mac-ibm-migration-tool/blob/main/images/Distribution/sign-notarize-4.png" width="80%">

## Apple documentation about Sign and Notarization of macOS App
* [Notarizing macOS Software Before Distribution](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution)
* [Resolving common notarization issues](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution/resolving_common_notarization_issues)
* [Create, export, and delete signing certificates](https://help.apple.com/xcode/mac/current/#/dev154b28f09)
* [Upload a macOS app to be notarized](https://help.apple.com/xcode/mac/current/#/dev88332a81e)