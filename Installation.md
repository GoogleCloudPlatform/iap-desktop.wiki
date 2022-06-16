## Prerequisites

To install IAP Desktop, you'll need:

* Windows 8, Windows Server 2012 or higher
* Internet access (at least to Google APIs), either directly, via NAT, or via a HTTP proxy

You do not need admin rights unless you are installing on Windows Server. 

To use IAP Desktop, you'll also need:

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

1. Double-click the downloaded installer package

   ![Start installer](images/01-installer.png)

1. Follow the instructions of the installer. Once you reach the 
   **Completed IAP Desktop Setup Wizard** step, click **Finish** to launch IAP Desktop:

   ![Finish installer](images/02-installer.png)

## Connecting to your Google Cloud project

You now set up IAP Desktop for first use:

1. On the Sign-in dialog, click **Sign in with Google**:

   ![Sign in](images/03-signin.png)

1. Follow the instructions in the browser to authorize IAP Desktop to access your Google Cloud project. 
1. In the **Add project** dialog, select the Google Cloud project that contains the instances that
   yout want to connect to, then click **Add project**.

   ![Select project](images/04-pick-project.png)

1. Notice that the project and all Windows VM instances are added to the **Project Explorer**
   window:

   ![Select project](images/05-explorer.png)


This completes the installation of IAP Desktop. 

## What's next

* Learn how to [connecting to a Windows VM by using Remote Desktop](Connecting-to-instances)
* See how you can [connect to Linux VMs by using SSH](Connecting-to-linux-instances)
* Review how IAP Desktop [protects your privacy and stores your credentials](Privacy)
