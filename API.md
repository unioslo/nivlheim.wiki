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
