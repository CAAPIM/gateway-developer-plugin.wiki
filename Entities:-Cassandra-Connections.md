This is a file containing the Cassandra Connections that are available in the gateway.
The Cassandra Connections configuration file is expected to be in the `config` directory. It should be either `cassandra-connections.yml` or `cassandra-connections.json`.

An example `cassandra-connections.yml` file would look like:
```yaml
  Test:
    keyspace: "Test"
    contactPoint: "Test"
    port: 9042
    username: "test"
    storedPasswordName: "gateway"
    compression: "LZ4"
    ssl: true
    properties:
      keepAlive: "true"
  ```
The above example will create one Cassandra Connection:
* with name `Test`
* with keyspace `Test`
* using port `9042`
* with username `test`
* with user `gateway`
* referring to the stored password named `gateway` (see [Stored Passwords documentation](./Entities:-Stored-Passwords))
* with compression `LZ4`
* with ssl enabled
* setting property `keepAlive` to `true`
          
The same JSON representation would look like:
```json
{
  "Test" : {  
   "keyspace": "Test",
   "contactPoint": "Test",
   "port": 9042,
   "username": "test",
   "storedPasswordName": "gateway",
   "compression": "LZ4",
   "ssl": true,
   "properties":{  
      "keepAlive":"true"
   }
 }
}
```

# Environment
Cassandra Connection configuration is environment configuration. It is not added to a deployment bundle and must be specified as environment.
In order to do so you can set an environment property with the name: `ENV.CASSANDRA_CONNECTION.<name>` where `<name>` is the name of the Cassandra Connection.

## Examples
YAML:
```
ENV.CASSANDRA_CONNECTION.Test: |-
 keyspace: Test
 contactPoint: Test
 port: 9042
 username: test
 storedPasswordName: gateway
 compression: LZ4
 ssl: true
 properties:
   keepAlive: 'true'
```
JSON:
```
ENV.CASSANDRA_CONNECTION.Test: '{
                                      "keyspace": "Test",
                                      "contactPoint": "Test",
                                      "port": 9042,
                                      "username": "test",
                                      "storedPasswordName": "gateway",
                                      "compression": "LZ4",
                                      "ssl": true,
                                      "properties": {
                                        "keepAlive": "true"
                                      }
                                    }'
```
This will create a Cassandra Connection called `Test`.