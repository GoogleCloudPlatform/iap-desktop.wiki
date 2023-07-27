| <br>:memo: This Wiki page has moved.<br><br> For the latest content, see [Connect to a Linux VM](https://googlecloudplatform.github.io/iap-desktop/connect-linux/) on the IAP Desktop documentation page.<br><br>|
| --- |



<details>
<summary><b>Prerequisites</b></summary>

To follow the steps in this guide, make sure that you meet the following prerequisites:

<ul>
 <li>You <a href='https://cloud.google.com/iap/docs/using-tcp-forwarding#create-firewall-rule'>created a firewall rule</a> that allows IAP to connect to port <code>22</code> of your Linux VM.</li>
</ul>
</details>

To connect to a Linux VM by using SSH, do the following:

1. In the **Project Explorer** tool window, right-click a VM instance and select **Connect**:

   ![Context menu](images/Connecting-SSH.png)


 1. IAP Desktop now [automatically publishes your SSH public key](https://cloud.google.com/compute/docs/instances/access-overview#managing_user_access), 
    creates an [IAP TCP forwarding tunnel](https://cloud.google.com/iap/docs/using-tcp-forwarding), and
    opens a terminal:
   
    ![SSH Terminal](images/SSH-Terminal.png)

## Customize connection settings

To customize the connection settings, you can use the **Connection Settings** tool window:

1.  In the **Project Explorer** tool window, right-click a VM instance and select **Connection Settings**.
1.  In the **Connection Settings** window, customize settings as needed. 

    ![Connection settings](images/Connection-Settings-SSH.png)

    If you specify a setting
    that deviates from the default, it is shown in bold typeface.

Instead of customizing settings for each VM instance individually, you can also specify settings that apply to 
an entire zone or projects:

1.  In the **Project Explorer** tool window, right-click a zone or project and select **Connection Settings**.
1.  In the **Connection Settings** window, customize settings as needed. The settings apply to all VM instances
    in the respective zone or project, unless explicitly overridden.

Note that IAP Desktop automatically detects when a VM instance uses 
[OS Login](https://cloud.google.com/compute/docs/instances/managing-instance-access).


## What's next

* See how you can [connect to Windows VMs by using Remote Desktop](Connecting-to-instances)
* Learn how to [troubleshoot common connection issues](Troubleshooting)
* See how you can [integrate IAP Desktop with your web browser](Browser-Integration)