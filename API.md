## API functions

#### `awaitingApproval` 

Retrieve the list of machines that are waiting to get manually approved to receive their first certificate.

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

#### `file`

Retrieve file contents and metadata.

Available fields: `fileId`, `filename`, `isCommand`, `lastModified`, `received`, `content`, `certfp`, `hostname`, `versions`

##### Examples:
* Retrieve the contents for the latest (newest) version of a file:  
`/api/v0/file?filename=/usr/sbin/dmidecode+-t+system&hostname=myhost.uio.no&fields=...`  
`/api/v0/file?filename=/etc/fedora-release&certfp=04E42F1F081827DA539FBEB961FAC952929C5ADA&fields=...`

* Retrieve the contents for a specific version of a file:  
`/api/v0/file?fileid=1234&fields=...`

<details><summary>Example response data</summary>

    {
        "fileId": 1234,
        "filename": "/usr/sbin/dmidecode -t system",
        "isCommand": true,
        "lastModified": "2018-02-08T13:00:22+01",
        "received": "2018-02-08T13:11:45+01",
        "content": "Line one\nLine two\nLine three",
        "certfp": "04E42F1F081827DA539FBEB961FAC952929C5ADA",
        "hostname": "bottleneck.example.no",
        "versions": [
            {
                "fileId": 1234,
                "lastModified": "2018-02-08T13:00:22+01"
            },
            {
                "fileId": 5678,
                "lastModified": "2018-01-02T03:04:05+01"
            }
        ]
    }

</details>

## API conventions
### Versioning
The API is versioned. The version is in the url: `/api/v0`.
[For other suggestions, read this.](https://www.troyhunt.com/your-api-versioning-is-wrong-which-is/)

A consequence of [Semantic Versioning](http://semver.org) is that the API is defined to be backwards compatible for anything but major version increments. Therefore, we only need to include the major version number in the API url.

When new major versions of the software are released, old API versions will be supported for a while, allowing clients time to migrate to new versions.

### Principles

- GET requests never cause any changes or modify any data on the server side
- Every function require that you specify which fields you want returned (the `fields` parameter)
- The server is stateless as far as the API is concerned
- The API returns data in JSON format
