IAP Desktop supports the following command line options:

<table>
<tr>
    <th>Switch</th>
    <th>Synopsis</th>
</tr>
<tr>
    <td><code>/url [url]</code></td>
    <td>
        Launch IAM Desktop and connect to instance specified by `[url]`. For details 
        on the supported URL format, see [Connecting to VM instances from within a web browser](Browser-Integration)
    </td>
</tr>
<tr>
    <td><code>/debug</code></td>
    <td>
        Launch IAM Desktop with debug logging enabled. Logs are saved to
        `%APPDATA%\Google\IAP Desktop\Logs`.
    </td>
</tr>
</table>

IAP Desktop maintains a single instance per user session. If you launch a second instance
of IAP Desktop, the first instance will be activated and brought to the front. 