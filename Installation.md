| <br>:memo: This Wiki page has moved.<br><br> For the latest content, see [Install IAP Desktop](https://googlecloudplatform.github.io/iap-desktop/install/) on the IAP Desktop documentation page.<br><br>|
| --- |

## Prerequisites

To install IAP Desktop, you need:

* Windows 8, Windows Server 2012 or higher
* Internet access (at least to Google APIs), either directly, via NAT, or via an HTTP proxy
* You do not need admin rights [unless you are installing on Windows Server](Troubleshooting#you-need-administrative-privileges-to-install-iap-desktop-on-windows-server). 

To use IAP Desktop, you also need:

* A [Google Cloud project](https://cloud.google.com/resource-manager/docs/creating-managing-projects). 
  If you are a **Project Owner** of the project, you have all permissions needed to use IAP Desktop. Otherwise, you need a combination of the following roles:
  * [Compute Viewer](https://cloud.google.com/compute/docs/access/iam) (to list and access VM instances)
  * [IAP-secured Tunnel User](https://cloud.google.com/iap/docs/managing-access#roles) (to use IAP TCP forwarding)
* A [firewall rule](https://cloud.google.com/vpc/docs/firewalls) that permits access from Identity-Aware-Proxy to VM instances. 
  You can create such a firewall rule by using the following command:

    ```
    gcloud compute firewall-rules create allow-rdp-ingress-from-iap \
        --direction=INGRESS \
        --action=allow \
        --rules=tcp:3389,tcp:22 \
        --source-ranges=35.235.240.0/20
    ```

    For further details on setting up permissions and firewall rules, see 
    [Preparing your project for IAP TCP forwarding](https://cloud.google.com/iap/docs/using-tcp-forwarding#preparing_your_project_for_tcp_forwarding).

## Installing IAP Desktop

To install IAP Desktop on your computer, follow these steps:

1. [Download the latest installer package](https://github.com/GoogleCloudPlatform/iap-desktop/releases/latest/download/IapDesktop.msi).
1. Double-click the downloaded `IapDesktop.msi` file to start the installation:

   ![Start installer](images/01-installer.png)

1. If you agree to the [Apache 2.0 license](https://github.com/GoogleCloudPlatform/iap-desktop/blob/master/LICENSE.txt),
   click **Install**. 
1. After the installation completes, click **Finish** to launch IAP Desktop:

   ![Finish installer](images/02-installer.png)

## Connecting to Google Cloud

You now set up IAP Desktop for first use:

1. On the Sign-in dialog, click **Sign in**:

   ![Sign in](images/03-signin.png)

   A web browser window opens.

1. Sign in with your Google user account.
1. On the **IAP Desktop wants to access your Google account** screen,
   allow IAP Desktop to _See, edit, configure, and delete your Google Cloud data_ by setting
   the checkbox to **enabled**:

   ![Consent screen](images/03-consent.png)

   IAP Desktop requires this [scope](https://developers.google.com/identity/protocols/oauth2/scopes) to
   access your Google Cloud projects, and to use IAP TCP forwarding.

1. Click **Continue** to complete the sign-in.
1. In the **Add project** dialog, select your Google Cloud projectand click **Add project**.

   ![Select project](images/04-pick-project.png)

   The **Project Explorer** now shows the project and all VM instances that the project contains:

   ![Project Explorer](images/05-explorer.png)

1.  Optionally, click **File > Add project** in the menu to add additional projects.

This completes the installation of IAP Desktop. 

## What's next

* Learn how to [connecting to a Windows VM by using Remote Desktop](Connecting-to-instances)
* See how you can [connect to Linux VMs by using SSH](Connecting-to-linux-instances)
* Review how IAP Desktop [protects your privacy and stores your credentials](Privacy)
