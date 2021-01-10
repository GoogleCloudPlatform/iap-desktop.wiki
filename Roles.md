The IAM roles required to use IAP Desktop depend on the feature set that you use:

| Feature                                                                       | Required IAM role(s) | Resource | 
| ----------------------------------------------------------------------------- | -------------------- | -------- |
| [Connect to VM instances from within a web browser](Browser-Integration)      | [IAP-secured Tunnel User](https://cloud.google.com/iam/docs/understanding-roles#cloud-iap-roles)  | VM instance or project |
| Add a project to the Project Explorer, listing VM instances                   | [Compute Viewer](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles) | Project |
| [Connect to VM instances](Connecting-to-instances) in Project Explorer        | [IAP-secured Tunnel User](https://cloud.google.com/iam/docs/understanding-roles#cloud-iap-roles)  | VM instance or project |
| Generate Windows logon credentials                                            | [Compute Instance Admin](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles) and [Service Account User](https://cloud.google.com/iam/docs/understanding-roles#service-accounts-roles) if the VM has an associated service account |VM instance/service account or project |
| View logs                                                                     | [Logs Viewer](https://cloud.google.com/iam/docs/understanding-roles#logging-roles) | Project |
| View serial port output                                                       | [Compute Viewer](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles) | VM instance or project |
| Analyzing VM instance and sole tenant node usage                              | [Compute Viewer](https://cloud.google.com/iam/docs/understanding-roles#compute-engine-roles), [Logs Viewer](https://cloud.google.com/iam/docs/understanding-roles#logging-roles), and optionally [Storage Object Viewer](https://cloud.google.com/iam/docs/understanding-roles#cloud-storage-roles) (to access audit logs exported to Cloud Storage) | Project |

You can use custom roles instead of predefined IAM roles.