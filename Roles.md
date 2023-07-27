| <br>:memo: This Wiki page has moved.<br><br> For the latest content, see [Configure IAP in your project](https://googlecloudplatform.github.io/iap-desktop/setup-iap/) on the IAP Desktop documentation page.<br><br>|
| --- |

The IAM roles required to use IAP Desktop depend on the feature set that you use.

_Note: You can use custom roles instead of predefined IAM roles._

## Add project to Project Explorer 

Required roles (on project):

* [Compute Viewer](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles)

## Connecting to Linux VM instances that use OS Login 

Required roles (on project or instance):

* [IAP-secured Tunnel User](https://cloud.google.com/iam/docs/understanding-roles#cloud-iap-roles)
* [Compute OS (Admin) Login role](https://cloud.google.com/compute/docs/access/iam#compute.osAdminLogin)
* [Service Account User](https://cloud.google.com/iam/docs/understanding-roles#service-accounts-roles) (only if the VM has an attached service account)

## Connecting to Linux VM instances that don't use OS Login 

Required roles (on project or instance):

* [IAP-secured Tunnel User](https://cloud.google.com/iam/docs/understanding-roles#cloud-iap-roles)
* [Compute Instance Admin](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles) 
* [Service Account User](https://cloud.google.com/iam/docs/understanding-roles#service-accounts-roles) (only if the VM has an attached service account)

## Connecting to Windows VM instances

Required roles (on project or instance):

* [IAP-secured Tunnel User](https://cloud.google.com/iam/docs/understanding-roles#cloud-iap-roles) 

## Connecting to Windows VMs from within a web browser

Required roles (on project or instance):

* [IAP-secured Tunnel User](https://cloud.google.com/iam/docs/understanding-roles#cloud-iap-roles)

## Generate Windows logon credentials   

Required roles (on project or instance):

* [Compute Instance Admin](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles) 
* [Service Account User](https://cloud.google.com/iam/docs/understanding-roles#service-accounts-roles) (only if the VM has an attached service account)

## View logs 

Required roles (on project):

* [Logs Viewer](https://cloud.google.com/iam/docs/understanding-roles#logging-roles)

## View serial port output or instance details

Required roles (on project or instance):

* [Compute Viewer](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles) 

## Analyzing VM instance and sole tenant node usage

Required roles (on project):

* [Compute Viewer](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles)
* [Logs Viewer](https://cloud.google.com/iam/docs/understanding-roles#logging-roles)
* [Storage Object Viewer](https://cloud.google.com/iam/docs/understanding-roles#cloud-storage-roles) (optional, to access audit logs exported to Cloud Storage)
