## API conventions
### Versioning
The API is versioned. The version is in the url: `/api/v1`.
[Here's an article about different ways to do API versioning.](https://www.troyhunt.com/your-api-versioning-is-wrong-which-is/)

A consequence of [Semantic Versioning](http://semver.org) is that the API is defined to be backwards compatible for anything but major version increments. Therefore, we only need to include the major version number in the API url.

When a new major version of the software is released, the old API can still be available through its old endpoint:  
`/api/v1`   
`/api/v2`   
The goal is to support old API versions for a while, allowing users time to migrate to new versions.

### Principles

- GET requests never cause any changes or modify any data on the server side
- Every function require that you specify which fields you want returned (the `fields` parameter)
- The server is stateless as far as the API is concerned
- The API returns data in JSON format

## API functions

### `file`

Retrieve file contents and metadata.

Available fields: `fileId`, `filename`, `isCommand`, `lastModified`, `received`, `content`, `certfp`, `hostname`, `versions`

Parameters: Either a `fileId` or a combination of `filename` and (`hostname` or `certfp`).
You can also add "format=raw" to retrieve just the file content (as text/plain),
as opposed to a JSON data structure.

Error codes: http 404 (Not Found) if no file fits the criteria.

##### Examples
* Retrieve the contents for the latest (newest) version of a file:  
  - `/api/v0/file?filename=/usr/sbin/dmidecode+-t+system&hostname=myhost.uio.no&fields=...`  
  - `/api/v0/file?filename=/etc/fedora-release&certfp=04E42F1F081827DA539FBEB961FAC952929C5ADA&fields=...`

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

##### Retrieve just the contents:  
- `/api/v0/file?fileId=41621&format=raw`
- `/api/v0/file?hostname=bn.example.no&filename=/usr/bin/lscpu&format=raw`

<details><summary>Example response data</summary>

	HTTP/1.1 200 OK
	Content-Type: text/plain; charset=utf-8
	Date: Wed, 25 Jul 2018 14:00:26 GMT
	Content-Length: 693

	Architecture:          x86_64
	CPU op-mode(s):        32-bit, 64-bit
	Byte Order:            Little Endian
	CPU(s):                2
	On-line CPU(s) list:   0,1
	Thread(s) per core:    1
	Core(s) per socket:    1
	Socket(s):             2
	NUMA node(s):          1
	Vendor ID:             GenuineIntel
	CPU family:            6
	Model:                 37
	Model name:            Intel(R) Xeon(R) CPU E7- 2850  @ 2.00GHz
	Stepping:              1
	CPU MHz:               1995.000
	BogoMIPS:              3990.00
	Hypervisor vendor:     VMware
	Virtualization type:   full
	L1d cache:             32K
	L1i cache:             32K
	L2 cache:              256K
	L3 cache:              24576K
	NUMA node0 CPU(s):     0,1

</details>

### `host`

Retrieve metadata and/or a file list for a given host machine.

Available fields: `ipAddress`, `hostname`, `lastseen`, `os`, `osEdition`,
`kernel`, `vendor`, `model`, `serialNo`, `certfp`,
`clientVersion`, `files`, `support`

Parameters: Either `hostname` or `certfp`.

Error codes: http 404 (not found) if no host fits the criteria.

##### Examples
- List the files on a host, and also some details:  
`/api/v0/host?hostname=bottleneck.example.no&fields=files,lastseen,kernel`

<details><summary>Example response data (all fields included):</summary>

    {
        "ipAddress": "123.123.123.123",
        "hostname": "bottleneck.example.no",
        "lastseen": "2018-02-08T11:22:33+01",
        "os": "Fedora 27",
        "osEdition": "Workstation",
        "kernel": "4.14.16-300.fc27.x86_64",
        "vendor": "Dell Inc.",
        "model": "OptiPlex 7010",
        "serialNo": "1YF2YF3",
        "certfp": "298376ACBDFCBAFDC589356864ABCDEF",
        "clientVersion": "0.2.0",
        "files": [
            {
                "filename": "/etc/redhat-release",
                "lastModified": "2018-02-08T13:00:22+01",
                "isCommand": false
            },
            {
                "filename": "/bin/uname -a",
                "lastModified": "2018-02-08T13:00:22+01",
                "isCommand": true
            },
            {
                "filename": "/usr/sbin/dmidecode -t system",
                "lastModified": "2018-02-08T13:00:22+01",
                "isCommand": true
            }
        ],
        "support": [
            {
                "start": "2018-01-02T11:22:33+01",
                "expires": "2018-02-03T11:22:33+01",
                "description": "On-site 4-hour premium support package",
                "hasExpired": true
            }
        ]
    }

</details>

### `hostlist`

Generate a list of hosts that fit certain criteria and specify which metadata fields you want in the list.

Available fields: `ipAddress`, `hostname`, `lastseen`, `os`, `osEdition`,
`kernel`, `vendor`, `model`, `serialNo`, `certfp`,
`clientVersion`

Parameters: Any from the "available fields" list.

- Wildcards: You can use `*` as a wildcard.  
`os=Fedora*`

- Multiple values (logical OR), comma-separated:
`os=Debian+8,Debian+9`

Operators:
- Equals: `hostname=myhost.mydomain.com`
- Not equals: `vendor!=Dell*`
- Less/more: `kernel<4.14`  
`hostname>a&hostname<b`

Sorting:
- Ascending: `sort=hostname`
- Descending: `sort=-lastseen` (notice the minus sign)

Lastseen relative time:
- `lastseen<2h`  seen less that 2 hours ago
- `lastseen>5m`  last seen earlier than 5 minutes ago  
s = seconds, m = minutes, h = hours, d = days

Limit the number of results:
- `limit=10` 

Jump to an offset in the result list (only makes sense if you also specify a sort order):
- `offset=20`

##### Examples
- List all hosts with names that start with "mech":  
`/api/v0/hostlist?fields=hostname&hostname=mech*`
- Get a list of the last 10 hosts that reported in:  
`/api/v0/hostlist?fields=hostname,certfp,lastseen&sort=-lastseen&limit=10`
- List all hosts that we haven't heard from in 3 hours:  
`/api/v0/hostlist?fields=hostname,ipAddress,lastseen&lastseen>3h`

<details><summary>Example response data:</summary>

    [
        {
            "ipAddress": "123.123.123.123",
            "hostname": "bottleneck.example.no"
        },
        {
            "124.124.124.124",
            "hostname": "other.example.no"
        }
    ]

</details>


#### Group and count

`/api/v0/hostlist?group=os`

<details><summary>Example response data:</summary>

    {
        "Fedora 26": 27,
        "Fedora 27": 78,
        "Windows 2008 R2": 51,
        "Windows 2012": 11,
        "macOS 10.13": 62
    }

</details>

### `searchpage`

Search files for content and return one page of hits.  
:information_source: This function is tailored to be used in a GUI. Another search function tailored to script use will be published later.

Available fields: You don't need to specify return fields for this function

Parameters:
- `q`: Text phrase to search for
- `page`: Which page number you want from all the results
- `hitsPerPage`: Page size, i.e. number of hits per page

##### Example

`/api/v0/searchpage?q=Apples+and+oranges&page=1&hitsPerPage=10`

<details><summary>Example response data (the query here was "27")</summary>

    {
        "query": "27",
        "numberOfHits": 3,
        "page": 1,
        "maxPage": 1,
        "hits": [
            {
                "fileId": 123,
                "filename": "/etc/redhat-release",
                "isCommand": false,
                "excerpt": "Fedora release <em>27</em> (Twenty Seven)",
                "hostname": "flyndre",
                "certfp": "ABCD1234ABCD1234ABCD1234",
                "displayNumber": 1
            },
            {
                "fileId": 456,
                "filename": "/bin/uname -a",
                "isCommand": true,
                "excerpt": "yndre 4.14.14-300.fc<em>27</em>.x86_64 #1 SMP Fri J",
                "hostname": "flyndre",
                "certfp": "DEFE3232DEFE3232DEFE3232",
                "displayNumber": 2
            },
            {
                "fileId": 789,
                "filename": "/usr/sbin/dmidecode -t system",
                "isCommand": true,
                "excerpt": "0x0100, DMI type 1, <em>27</em bytes System Inform",
                "hostname": "flyndre",
                "certfp": "DCBA4321DCBA4321DCBA4321",
                "displayNumber": 3
            }
        ]
    }

</details>

### `status`

Returns status information useful for monitoring.

Available fields: You don't need to specify return fields for this function

Parameters: none

##### Example

`/api/v0/status`

<details><summary>Example response data</summary>

    {
        "filesLastHour": 325,
        "numberOfMachines": 11,
        "numberOfFiles": 135,
        "reportingPercentage": 94,
        "parseQueueSize": 52,
        "taskQueueSize": 17,
        "failingTasks": 0,
        "ageOfNewestFile": 3.45678,
        "throughputPerSecond": 137,
        "lastExecutionTime": {
            "handleDNSchangesJob": 5.6169376,
            "parseFilesJob": 0.00103298,
            "pruneOldFilesJob": 77.20923,
            "scanQueueDirJob": 0.003824931
        },
        "errors": {
            "pruneOldFilesJob": "read unix @-\u003e/var/run/postgresql/.s.PGSQL.5432: read: connection reset by peer"
        }
    }

</details>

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
