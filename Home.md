### Deploy the App using the "Microsoft Store app (new)" app type
The easiest way to deploy the Intune Printer Mapping agent is to use the Microsoft Store app (New) type in Intune. This way you will always get the latest release and automatic updates through the Microsoft Store and reduce service tasks.

1. Login to [Intune Management Portal](https://rc-devicemanagement.portal.azure.com/).
2. Navigate to **Windows** > **Windows apps**.
2. Create a **new app** and select the app type **Microsoft Store app (new)**.
3. Click on **Search the Microsoft Store app (new)** and search for the Intune Printer Mapping App from the search field. Select the **Intune Printer Mapping** entry and click the "**Select**" button.
4. Customize entries as they fit your needs and click "**Next**" to continue.
5. You can chose to **assign Scope Tags** or **assign the app** directly to a group.
6. Finish the Wizard by clicking "**Create**".

### Setup Autostart
The Intune Printer Mapping App will register itself as an automatic startup app. **However the autostart is disabled as long as the app has not been started at least once or has an explicit permission.** To grant the app an explicit permission we need to setup a Restriction profile in Microsoft Intune.

You can create a new restriction profile or use an existing one. To permit the app you have to go into the App Store section and enter the following value to the startup apps textarea:

<em>HaukeGtze.IntunePrinterMapping_6bk20wvc8rfx2</em>
<img src="https://github.com/Weatherlights/Intune-Network-Drive-Mapping-Tool/blob/7279c1542c8f514511c25afbfe58b4bd7061d54c/Documentation/img/configurestartup.png" alt="Configure startup app"/>


### Import a new ADMX template in Microsoft Intune.
1. Download the  [latest archive](https://github.com/Weatherlights/Intune-Printer-Mapping/releases) which includes the needed .admx and .adml files.
2. Unpack the downloaded archive. It contains the following two files:
- **Intune Printer Mapping.admx**: administrative template
- **Intune Printer Mapping.adml**: language file for administrative template

Those two files are **required** for importing a new ADMX template in Microsoft Intune.

>***Info:** ADMX policies contain administrative templates. These in turn contain the metadata of Windows group policies, which can be applied to Windows-based end devices, among other things.*

3. Procedure to import a new ADMX template:

Login to [Intune Management Portal](https://rc-devicemanagement.portal.azure.com/)

Navigate to **Devices** > **Windows** > **Configuration** > **Import ADMX** > Click on **Import**

- **ADMX**: "Intune Printer Mapping.admx"
- **ADML**: "Intune Printer Mapping.adml"

Click on "**Next**" and wait until uploading process is completed.

### Setting up new configuration policy for Intune Printer Mapping.

1. Create a new policy for Intune Printer Mapping

Login to [Intune Management Portal](https://rc-devicemanagement.portal.azure.com/)

Navigate to **Devices** > **Windows** > **Configuration** > **Policies** > **Create** > **New Policy** > **Windows 10 and later** > **Templates** > **Imported Administrative templates (Preview)** > Click on **Create**

**Basics tab:**
- **Name:** Enter a proper name for your Policy
- **Description:** Enter a proper description for your Policy

**Configuration Settings:**

Navigate to **Machine Configuration** > **Intune Printer Mapping** > **Configuration** > **Enable Intune Printer Mapping**
- **Value:** Enabled

> **Important:** You must set this value in each Intune Printer Mapping policy so that the tool can interpret and apply it. 

Navigate to **User Configuration** > **Intune Printer Mapping** > **Drives** > **Drive X**
- **Path:** \\\Path\to\your\Share

>***Important:** Provide a username and password only if authentication should be done with a dedicated user. Do not supply any values if passthrough authentication should be used **(recommended)**.*

> You can configure multiple Intune Printer Mappings in one policy.

2. Assign the created policy to a suitable group.

### Check configuration on device.

1. Check that the application Intune Printer Mapping is already installed.

> You'll find the application at the start menu with the name "Laufwerke verbinden".

2. Check the currently mapped network drives in your explorer.

> If you just configured the new ploicy you should wait a few minutes or you can trigger a manual sync in the company portal or restart your device to get the newest configurations.

# Troubleshooting
## A printer does not show up
* Check wether the drivers are already installed (The tool does not do that for you).
* The configured path may not be accessible
* There may be a problem with the permissions. The user may not have the print permission on the printer object on the on-premises printer server. Note that all printer connections done with user permissions (Even those for machines).

## How can I verify that the configuration is already active?
You check the following registry key: `HKEY_CURRENT_USER\Software\Policies\weatherlights.com` and `HKEY_LOCAL_MACHINE\Software\Policies\weatherlights.com`

## Where can I find the log files in case I need to do some more debugging?
You can find the log in the following folder: `%LOCALAPPDATA%\Packages\HaukeGtze.IntunePrintMapping_6bk20wvc8rfx2\LocalCache\Roaming\weatherlights.com`.