| <br>:memo: This Wiki page has moved.<br><br> For the latest content, see [Overview](https://googlecloudplatform.github.io/iap-desktop/) on the IAP Desktop documentation page.<br><br>|
| --- |


IAP Desktop is a Remote Desktop and SSH client that lets you connect to your Google Cloud VM instances from anywhere.


## Connect to Windows VMs with Remote Desktop

<a href='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/RemoteDesktop_1400.gif?raw=true'>
<img src='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/RemoteDesktop_350.png' align='right'>
</a>

IAP Desktop is a [full-featured Remote Desktop client](https://github.com/GoogleCloudPlatform/iap-desktop/wiki/Connecting-to-instances) that lets you:

*   Use multiple Remote Desktop sessions at the same time
*   Switch between full-screen and tabbed Remote Desktop sessions
*   Upload and download files over SFTP

To help you authenticate to Windows VMs, IAP Desktop can:

*   Automatically generate Windows credentials by using the Compute Engine guest agent environment
*   Encrypt and store your Windows credentials locally

:arrow_forward: [Show screencast](https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/RemoteDesktop_1400.gif?raw=true)

<img src='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/pix.gif' width='100%' height='1'>

## Connect to Linux VMs with SSH

<a href='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/SSH_1400.gif?raw=true'>
<img src='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/SSH_350.png?raw=true' align='right'>
</a>

IAP Desktop [includes an SSH client and terminal](https://github.com/GoogleCloudPlatform/iap-desktop/wiki/Connecting-to-linux-instances) so that you can:

*   Use multiple SSH sessions in parallel, and switch between them using tabs
*   Upload and download files using SFTP

To help you authenticate to Linux VMs, IAP Desktop can:

*   Automatically create and publish SSH keys to [OS Login](https://cloud.google.com/compute/docs/oslogin) or [metadata](https://cloud.google.com/compute/docs/connect/add-ssh-keys#metadata)
*   Use OS Login [2-factor authentication](https://cloud.google.com/compute/docs/oslogin/set-up-oslogin)
*   Store our SSH keys locally using Windows CNG

:arrow_forward: [Show screencast](https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/SSH_1400.gif?raw=true)

<img src='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/pix.gif' width='100%' height='1'>


## Manage VMs across projects

<a href='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/Manage_1400.gif?raw=true'>
<img src='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/Manage_350.png?raw=true' align='right'>
</a>

IAP Desktop gives you a consolidated view of your VMs and lets you:

*   Connect to VMs across multiple projects and Google Cloud organizations
*   [View diagnostics information](https://github.com/GoogleCloudPlatform/iap-desktop/wiki/Viewing-instance-activity)
    such as logs and serial port output
*   Perform common operations such as starting or stopping VMs


:arrow_forward: [Show screencast](https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/Manage_1400.gif?raw=true)

<img src='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/pix.gif' width='100%' height='1'>

Learn more about...
* [Viewing instance details](Viewing-instance-details)
* [Viewing instance activity](Viewing-instance-activity)

<img src='https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/doc/images/pix.gif' width='100%' height='1'>
