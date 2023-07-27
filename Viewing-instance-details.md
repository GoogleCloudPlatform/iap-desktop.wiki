| <br>:memo: This Wiki page has moved.<br><br> For the latest content, see [Instance properties window](https://googlecloudplatform.github.io/iap-desktop/toolwindow-instance-properties/) on the IAP Desktop documentation page.<br><br>|
| --- |

You can inspect a VM instance by using the **Instance details** tool window

1. In the **Project Explorer** tool window, right-click a VM instance and select **Show details**
   to open the **Instance details** tool window.
2. The **Instance details** shows the following information

    * Basic information about the name and size of the VM instance
    * The internal and external IP address of the VM instance
    * Information about the operating system version and SKU deployed 
      on the VM instance. This information is obtained from 
      [OS inventory management](https://cloud.google.com/compute/docs/instances/os-inventory-management)
    * An indication whether the VM is running on a [sole-tenant node](https://cloud.google.com/compute/docs/nodes/sole-tenant-nodes)

    ![Instance details](images/Instance-Details.png)


    If you haven't enabled OS inventory management, some of the information will not be available and
    you will see the following warning instead:

    ![Instance details warning](images/Instance-Details-Warning.png)

    For details on enabling OS inventory management, see
    [Enable guest attributes and OS inventory management](https://cloud.google.com/compute/docs/instances/view-os-details#enable-guest-attributes).

## What's next

* Learn how you can [view instance activity](Viewing-instance-activity)