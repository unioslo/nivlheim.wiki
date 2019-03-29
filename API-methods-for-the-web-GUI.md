These API methods exist mainly to support the web GUI, and are probably not useful for anything else.

### `awaitingApproval` 

Retrieve the list of machines that are waiting to get manually approved to receive their first certificate.

Available fields: `ipAddress`, `reverseDns`, `hostname`, `approvalId`, `received`

Parameters: none

Example:
`/api/v0/awaitingApproval?fields=ipAddress,reverseDns,hostname,approvalId,received`

<details><summary>Example response data</summary>

    {
        "awaitingApproval": [
            {
                "approvalId": 1,
                "ipAddress": "127.0.0.1",
                "reverseDns": "localhost",
                "hostname": "somehost.local",
                "received": "2018-02-13T08:18:08+01:00"
            },
            {
                "approvalId": 2,
                "ipAddress": "129.240.202.63",
                "reverseDns": "callisto.uio.no",
                "hostname": "somethingelse.local",
                "received": "2018-02-13T08:18:08+01:00"
            }
        ]
    }

</details>

##### Approve / reject
* Approve a machine: 
`PUT /api/v0/awaitingApproval/<approvalId>?hostname=<hostname>`

* Reject a machine: 
`DELETE /api/v0/awaitingApproval/<approvalId>`

##### Pre-approve
```
POST /api/v0/awaitingApproval
hostname=foo.example.com&ipAddress=1.2.3.4
``` 

### `settings/customfields`
### `settings/ipranges`
### `keys`
### `resetWaitingTimeForFailedTasks`
### `oauth2/start`
### `oauth2/redirect`
### `oauth2/logout`
