IAP Desktop supports the following command line options:

| Switch | Synopsis |
| ------ | -------- |
| `/url [url]` | Launch IAM Desktop and connect to instance specified by `[url]`. For details on the supported URL format, see [Connecting to VM instances from within a web browser](Browser-Integration) |
| `/debug`     |  Launch IAM Desktop with debug logging enabled. Logs are saved to `%APPDATA%\Google\IAP Desktop\Logs`.

IAP Desktop maintains a single instance per user session. If you launch a second instance
of IAP Desktop, the first instance will be activated and brought to the front. 