These API methods exist mainly to support the web GUI, and are probably not useful for anything else.

### `manualApproval` 

Retrieve the list of machines that are waiting to get manually approved to receive their first certificate.

Available fields: `ipAddress`, `reverseDns`, `hostname`, `approvalId`, `received`, `approved`

Parameters: none

Example:
`/api/v0/manualApproval?fields=ipAddress,reverseDns,hostname,approvalId,received,approved`

<details><summary>Example response data</summary>

    {
        "manualApproval": [
            {
                "approvalId": 1,
                "ipAddress": "127.0.0.1",
                "reverseDns": "localhost",
                "hostname": "somehost.local",
                "received": "2018-02-13T08:18:08+01:00",
                "approved": null
            },
            {
                "approvalId": 2,
                "ipAddress": "129.240.202.63",
                "reverseDns": "callisto.uio.no",
                "hostname": "somethingelse.local",
                "received": "2018-02-13T08:18:08+01:00",
                "approved": true
            }
        ]
    }

</details>

##### Approve / reject
* Approve a machine: 
```
PATCH /api/v0/manualApproval/<approvalId>
hostname=<hostname>&approved=true
```

* Reject a machine: 
```
PATCH /api/v0/manualApproval/<approvalId>
approved=false
```

##### Pre-approve
```
POST /api/v0/manualApproval
hostname=foo.example.com&ipAddress=1.2.3.4&approved=true
``` 

### `settings/customfields`
### `settings/ipranges`
### `keys`
### `resetWaitingTimeForFailedTasks`
### `oauth2/start`
### `oauth2/redirect`
### `oauth2/logout`
