# Installation

## Prerequisites

To install IAP Desktop, you'll need:

* Windows 8 or higher 
* No admin rights 

On Windows Server, you'll need:

* Windows Server 2012 or higher
* Admin rights (Windows Server diables per-user installations by the default)

To use IAP Desktop, you'll need:

* Internet access (at least to Google APIs), either directly, via NAT, or proxy
* A Google Cloud project and the following roles (granted by project or by VM instance):
  * _Compute Instance Admin_ to list and access VM instances
  * _IAP-secured Tunnel User_ to use IAP TCP forwarding
  * _Service Account User_ (optional) to generate Windows credentials

## Installation

To install IAP Desktop, follow these steps:

1. Double-click the downloaded installer package
1. Follow the instructions of the installer. Once you reach the 
   **Completed IAP Desktop Setup Wizard** step, click **Finish** to launch IAP Desktop:

   ![MSI](images/02-installer.png)

1. Because this is the first time you use IAP Desktop, you are prompted to sign in.

   ![Sign in](images/03-signin.png)

1. Click **Sign in with Google** and follow the instructions in the browser. 
1. In the **Add project** dialog, type the name or ID of a Google Cloud project that contains
   Windows VM instances, then click **OK**.

   ![Select project](images/04-pick-project.png)

1. Notice that the project and all Windows VM instances are added to the **Project Explorer**
   window:

   ![Select project](images/05-explorer.png)


This completes the installation of IAP Desktop. 

<!-- Next, learn how to [configure Identity-Aware-Proxy access to your project](IAP-Setup).-->