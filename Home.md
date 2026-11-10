# Deprecated Documentation Notice: As of version 2.0.0, please refer to the project's [GitHub Pages](https://ibm.github.io/mac-ibm-migration-tool/)


# Welcome to the IBM Data Shift wiki!

**Current Version: 1.4.0** (Released: 2026-02-20)

In this wiki, you'll find useful information about the app, how to use it, and how to customize it for your organization or team.

Follow this step-by-step process to get up to speed with deploying your customized instance of IBM Data Shift.

## What's New in v1.4.0

- **Architecture Compatibility Checking**: Automatically detects and warns about incompatible applications (Intel vs. Apple Silicon)
- **Regular Expression Support**: URL exclusion and allow lists now support regex patterns for advanced filtering
- **Enhanced Welcome Screen**: Redesigned interface with actionable buttons and IBM Plex font
- **Improved Stability**: Bug fixes for migration process reliability

For complete release notes, see the [CHANGELOG](../blob/main/CHANGELOG.md).

# 1 - Rebrand the App
The rebranding process is straightforward. You’ll need to customize a few elements such as the app icon, app name, and a few other minor details. Follow the detailed process outlined [here](../wiki/How-to-rebrand-the-app).

# 2 - Customise the behaviour of the App
Once you are familiar with the "standard" behavior of the app, as described [here](../wiki/How-To-Use-IBM-Data-Shift), you can explore how to further customize it to better suit your needs.

While the main workflow of the app (the migration process) isn’t highly customizable, the post-migration steps and startup checks certainly are.

## Startup Checks
By default, at startup, the app checks whether the device it's running on is managed in a recognized environment. Follow [this guide](../wiki/Setup-MDM-Check-and-Inventory-Update-Step) to configure this check.

## Post Migration Steps
After the migration, the app performs some post-migration steps on the new device.

These steps include:
* Apple ID login check
* Jamf Inventory Update

To enable or disable these steps, follow [this guide](../wiki/App-Custom-Settings), which explains how to deploy custom settings for the app.

## Terms & Conditions Acceptance
The app can be configured to require users to accept Terms and Conditions before proceeding with migration. This feature is useful for organizations that need explicit user consent for data handling. Follow [this guide](../wiki/App-Custom-Settings) to configure T&C acceptance, privacy policy links, and third-party notices.

## User Interface Customization
Beyond the standard branding options, you can now:
* Customize the icon displayed on each page of the migration workflow
* Control whether to show version and copyright information on the welcome page
* Show or skip the migration summary/recap page for a streamlined experience

These customizations can be deployed via configuration profile without recompiling the app. See the [custom settings guide](../wiki/App-Custom-Settings) for details.

## Local Path included or excluded from Migration
IBM Data Shift offers various migration options:

* **Lite**: Only the Desktop and Documents folders are migrated.
* **Complete**: All applications, user preferences, and the entire User folder are migrated (with the exception of the **Library** folder, where only **Application Support** and **Preferences** folders are included).
* **Advanced Selection**: Users can manually select what to migrate from the files and applications included in the "Complete" option.

In the `AppContext.swift` file, there are four arrays:
* `urlExclusionList` -> Defines the local paths excluded from the migration scan.
* `explicitAllowList` -> Defines the local paths explicitly included in the migration scan. If a subpath of an excluded path (defined in the `urlExclusionList`) is included in the `explicitAllowList`, it will still be migrated.
* `excludedFiles` -> Defines the file extensions excluded from the migration scan.
* `excludedFilePrefixes` -> Defines the file name prefixes excluded from the migration scan (e.g., temporary files starting with "temp_").

Administrators can customize these arrays, but be aware that including large directories may significantly slow down the pre-migration scan and increase the app’s memory usage.

We recommend customizing these arrays if there are specific apps you want to exclude from migration or paths with configurations you want users to migrate.

**New in v1.4.0:** These arrays now support regular expressions in path components for more flexible pattern matching. See the [custom settings guide](../wiki/App-Custom-Settings) for examples.

# 3 - Archive, Sign and Notarise the App
Once everything is ready, all that’s left is to sign the app, submit it to Apple’s services for notarization, and export the result. To do this, follow [this guide](../wiki/Sign,-Notarise-and-Distribute-the-App), which will walk you through the process step by step.

# 4 - Distribute the App
When distributing the app, don't forget that IBM Data Shift requires full disk access on the device. We recommend deploying a PPPC profile to devices with the app installed to prevent multiple prompts for access to folders and files.
Follow the detailed process outlined [here](../wiki/PPPC-Configuration-Profile-Deployment)

You can also deploy a single profile that includes both the custom settings and the PPPC payload together.

# 5 - Learn About Security and Architecture

For technical teams, security reviewers, and developers:

* **[Security Architecture](../wiki/Security-Architecture)** - Comprehensive overview of security features, encryption, and compliance
* **[Architecture Overview](../wiki/Architecture-Overview)** - Technical architecture, data flow, and system integration details

These resources are essential for security assessments, compliance reviews, and understanding the technical implementation.