## Usage of Google APIs

IAP Desktop accesses Google Cloud Platform to:

* establish [Cloud IAP TCP tunnels](https://cloud.google.com/iap/docs/tcp-forwarding-overview) to VM instances
* list VMs and obtain metadata and logs for VM instances  
* generate Windows logon credentials if requested

The application uses the following Google APIs for this purpose:

* [Compute Engine API](https://cloud.google.com/compute/docs/reference/rest/v1/)
* [Resource Manager API](https://cloud.google.com/resource-manager/reference/rest)
* [OAuth 2](https://developers.google.com/identity/protocols/OAuth2)

If you use IAP Desktop to [analyze VM instance usage](Analyzing-usage), the application accesses
the following additional Google APIs:

* [Cloud Logging API](https://cloud.google.com/logging/docs/reference/v2/rest)
* [Cloud Storage API](https://cloud.google.com/storage/docs/json_api/v1)

IAP Desktop does not disclose or transmit any data to APIs other than the
ones listed above. 

## Storage of credentials

When you use the application for the first time, you have to authorize it to 
access your Google Cloud Platform on your behalf. As a result of this authorization,
the application receives an OAuth refresh token which allows it to re-authenticate 
automatically the next time you use it. This refresh token
is encrypted by using the [Windows Data Protection API](https://en.wikipedia.org/wiki/Data_Protection_API)
(DPAPI) and stored in the _current user_ part of the Windows registry. 

You can revoke your authorization at any time by selecting **File > Sign out and exit**
in the menu.

IAP Desktop allows you to save additional credentials:

* Credentials used for connecting to the Remote Desktop of VM instances
* HTTPS proxy credentials

These credentials are also stored in the _current user_ part of the Windows registry. Like the OAuth refresh token,
all passwords are encrypted by using the DPAPI before storage.