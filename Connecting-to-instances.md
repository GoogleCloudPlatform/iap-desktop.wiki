| <br>:memo: This Wiki page has moved.<br><br> For the latest content, see [Connect to a Windows VM](https://googlecloudplatform.github.io/iap-desktop/connect-windows/) on the IAP Desktop documentation page.<br><br>|
| --- |


<details>
<summary><b>Prerequisites</b></summary>

To follow the steps in this guide, make sure that you meet the following prerequisites:

<ul>
 <li>You <a href='https://cloud.google.com/iap/docs/using-tcp-forwarding#create-firewall-rule'>created a firewall rule</a> that allows IAP to connect to port <code>3389</code> of your Windows VM.</li>
</ul>
</details>

To connect to a Windows VM by using Remote Desktop (RDP), do the following:

1. In the **Project Explorer** tool window, right-click a VM instance and select **Connect**:

   ![Context menu](images/Connecting.png)

1. If this is the first time you connect to the VM instance, you'll see a prompt:
   
   ![Credential prompt](images/Credential-Prompt.png)

   * Select **Generate new credentials** to [create a Windows user account](https://cloud.google.com/compute/docs/instances/windows/creating-passwords-for-windows-instances)
     on the selected VM instance and to connect using this account.  Creating a Windows user account requires [special permissions](https://cloud.google.com/compute/docs/instances/windows/creating-passwords-for-windows-instances#permissions-required-for-this-task).
    If you do not have these permissions, this option is not shown.

   * Select **Configure credentials** to jump to the **Connection Settings** tool window where you can
     specify and save Windows credentials. IAP Desktop will use these saved credentials in subsequent
     connection attempts.

   * Select **Connect without configuring credentials** if you do not want to save any credentials. You will still
     see a credential prompt, but the username and password will not be saved for future use.

 1. IAP Desktop now automatically creates an [IAP TCP forwarding tunnel](https://cloud.google.com/iap/docs/using-tcp-forwarding) and
    connects you to the Remote Desktop of the Windows VM:

    ![RDP Session](images/RDP-Session.png)

## Customize connection settings

To customize the connection settings, you can use the **Connection Settings** tool window:

1.  In the **Project Explorer** tool window, right-click a VM instance and select **Connection Settings**.
1.  In the **Connection Settings** window, customize settings as needed. 

    ![Connection settings](images/Connection-Settings.png)

    If you specify a setting
    that deviates from the default, it is shown in bold typeface.

Instead of customizing settings for each VM instance individually, you can also specify settings that apply to 
an entire zone or projects:

1.  In the **Project Explorer** tool window, right-click a zone or project and select **Connection Settings**.
1.  In the **Connection Settings** window, customize settings as needed. The settings apply to all VM instances
    in the respective zone or project, unless explicitly overridden.


## What's next

* See how you can [connect to Linux VMs by using SSH](Connecting-to-linux-instances)
* Learn how to [troubleshoot common connection issues](Troubleshooting)
* See how you can [integrate IAP Desktop with your web browser](Browser-Integration)