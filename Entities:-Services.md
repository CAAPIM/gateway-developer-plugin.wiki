This is a file containing the services that are exposed in the Gateway.
The service configuration file is expected to be in the `config` directory. It should be either `services.yml` or `services.json`.

An example `services.yml` file would look like:
```yaml
  example project/internal-service:
    policy: example project/policy.xml
    httpMethods:
    - GET
    - POST
    - PUT
    - DELETE
    url: "/example"
    properties:
      key: "value"
      key.1: "value.1"
  example project/external-service:
    policy: example project/policy.xml
    httpMethods:
    - POST
    - PUT
    url: "/example-project"
  ```
The above example will expose two services using the same underlying policy:
* A service called `internal-service` at `/example`
  * Using HTTP Methods `GET`,`POST`, `PUT`, `DELETE` 
  * Its policy coming from the policy file located at: `example project/policy.xml`
  * Two service properties:
    * `key` = `value`
    * `key.1` = `value.1`
* A service called `external-service` at `/example-project` 
  * Using HTTP Methods `POST`, `PUT` 
  * Its policy coming from the policy file located at: `example project/policy.xml`

The above file has the following organization:
```yaml
<path-to-service-on-gateway>:
  <service-description>
```
where `<service-description>` defines the `policy` that the service will use, lists `httpMethods`, the `url` the service is exposed at, and the `properties` it has.

The same JSON representation would look like:
```json
{
   "example project/internal-service": {
      "policy": "example project/policy.xml",
      "httpMethods": [
         "GET",
         "POST",
         "PUT",
         "DELETE"
      ],
      "url": "/example",
      "properties": {
         "key": "value",
         "key.1": "value.1"
      }
   },
   "example project/external-service": {
      "policy": "example project/policy.xml",
      "httpMethods": [
         "POST",
         "PUT"
      ],
      "url": "/example-project"
   }
}
```

## Service Properties
In order to create a service property that should be specified as an environment variable the service property should ve prefixed with `ENV.`. For example:
```yaml
  solution/my-service.xml:
    httpMethods:
    - GET
    url: "/my-service"
    properties:
      ENV.rate-limit:
```
You can then use this service property in your policy by referring to it using: `${service.property.ENV.rate-limit}`

# Environment
Services cannot currently be created using environment properties. However, this is being considered.