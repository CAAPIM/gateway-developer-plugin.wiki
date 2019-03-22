This is a file containing the services that are exposed in the Gateway.
The service configuration file is expected to be in the `config` directory. It should be either `services.yml` or `services.json`.

An example `services.yml` file would look like:
```yaml
  example project/internal-service:
    policy: "example project/policy.xml"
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
    policy: "example project/policy.xml"
    httpMethods:
    - POST
    - PUT
    url: "/example-project"
  soap project/soap-service:
    policy: "soap project/soap-policy.xml"
    httpMethods:
    - POST
    - GET
    url: "/soap-project"
    wsdl:
      path: "soap project/soap-wsdl.wsdl"
      rootUrl: "/url/for/wsdl/file"
      soapVersion: "1.1"
      wssProcessingEnabled: true
  ```
The above example will expose total three services, two services using the same underlying policy and third one a soap service:
* A service called `internal-service` at `/example`
  * Using HTTP Methods `GET`,`POST`, `PUT`, `DELETE` 
  * Its policy coming from the policy file located at: `example project/policy.xml`
  * Two service properties:
    * `key` = `value`
    * `key.1` = `value.1`
* A service called `external-service` at `/example-project` 
  * Using HTTP Methods `POST`, `PUT` 
  * Its policy coming from the policy file located at: `example project/policy.xml`
* A service called `soap-service` at `/soap-project`
  * Using HTTP Methods `POST`, `GET` 
  * Its policy coming from the policy file located at: `soap project/soap-policy.xml`
  * soap version is 1.1
  * Requests coming to this endpoint will be processed for WS Security (`wssProcessingEnabled`)
  * The `path` property under wsdl points to the content of the wsdl file specified by the path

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
   },
   "soap project/soap-service": {
      "policy": "soap project/soap-policy.xml",
      "httpMethods": [
         "POST",
         "GET"
      ],
      "url": "/soap-project",
      "wsdl": {
         "path": "soap project/soap-wsdl.wsdl"
         "rootUrl": "/url/for/wsdl/file",
         "soapVersion": "1.1",
         "wssProcessingEnabled": true,
         }
      }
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