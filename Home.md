![IAP Desktop](images/Artwork.png)

IAP Desktop is a Windows application that allows you to manage multiple Remote Desktop connections 
to Windows VM instances that run on Google Cloud. IAP Desktop uses 
[Identity-Aware-Proxy TCP tunneling](https://cloud.google.com/iap/docs/tcp-forwarding-overview) to 
connect to VM instance, combining the convenience of a Remote
Desktop connection manager with the advantages of Identity-Aware-Proxy.


## Security

Using RDP over a Cloud IAP TCP forwarding has several key advantages:

* You can connect to VM instance that do not have a public IP address or NAT access to the internet.
* Because the TCP forwarding tunnel is established over HTTPS, you can connect even if your workstation
  is behind a corporate firewall or proxy.
* You can control who should be allowed to connect to a VM in a fine-grained manner by using 
  [Cloud IAM](https://cloud.google.com/iap/docs/using-tcp-forwarding#configuring_access_and_permissions).
* You do not need to expose RDP over the public internet. 

![Architecture](/GoogleCloudPlatform/iap-windows-rdc-plugin/raw/master/doc/images/Architecture.svg?sanitize=true)

## Convenience

IAP Desktop also provides a number of additional features 
that make working with Windows VMs on Google Cloud more convinient:

* _Generate Windows logon credentials_ 
  lets you create a user and [generates a password for a Windows VM instance](https://cloud.google.com/compute/docs/instances/windows/creating-passwords-for-windows-instances). The credentials are encrypted by using the [Windows Data Protection API](https://en.wikipedia.org/wiki/Data_Protection_API) (DPAPI) and stored in the _current user_ part of the Windows registry.
* _Show serial port output_ tails the [serial port output](https://cloud.google.com/compute/docs/instances/viewing-serial-port-output)
  of an instance. This feature allows you to observe the boot process or analyze startup issues.
* _Open in Cloud Console_ takes you to the instance details in the Cloud Console.
* _Show Stackdriver logs_ takes you to the logs of the VM instance.
Learn more about [installing](Installation) and [using IAP Desktop](Quickstart).


## How-to guides

* [Setting up IAP-Desktop](Installation)
* [Connecting to VM instances](Connecting-to-instances)
* [Connecting to VM instances from within a web browser](Browser-Integration)
* [Viewing instance details](Viewing-instance-details)
* [Viewing instance activity](Viewing-instance-activity)
* [Analyzing VM instance usage](Analyzing-usage)
* [Troubleshooting](Troubleshooting)