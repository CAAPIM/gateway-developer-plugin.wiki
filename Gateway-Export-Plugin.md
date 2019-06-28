The Gateway Export plugin exports current configurations from an existing Gateway, converts them into the plugin format, and stores it in the local directory structure, allowing for pushing to a VCS system.
## Specifying Gateway Export and Gateway Connection Properties
In order to export from a Gateway you need to specify Gateway Export properties and Gateway connection properties. Below is a complete GatewayExportConfig and GatewayConnection configuration. At a minimum, you'll need to provide the `folderPath` and `url`. If `userName` and `userPass` are not specified, they'll be defaulted to `admin` and `password` respectively.
```gradle

GatewayExportConfig {
    folderPath = '/my-solution'
}

GatewayConnection {
    url = 'https://localhost:8443/restman'
    userName = 'admin'
    userPass = 'password'
}
```

## Using the Gateway Export Plugin
The plugin adds the following tasks:

### export-raw
This will export a bundle from the Gateway using the configuration from the GatewayConnection. It will save the exported bundle to: `build/gateway/<project-name>.raw.bundle`

### sanitize-export
This will sanitize an exported bundle. It will save the sanitized bundle to: `build/gateway/<project-name>.sanitized.bundle`

### export
This will export and explode the bundle to `src/main/gateway`. This can then be locally modified and checked into a version control repository.

### clean-export
This will delete everything in the `src/main/gateway` directory.

## Customizing the Default Plugin Configuration
You can customize the source solution directory location and the location to put the built bundle file by setting the `GatewaySourceConfig`. For example:
```groovy
GatewayExportConfig {
    solutionDir = new File("export/gateway/solution")
    rawBundle = new File("gateway/raw-bundle.bundle")
    sanitizedBundle = new File("gateway/sanitized-bundle.bundle")
}
```
The above will make the solution directory `export/gateway/solution`. It will put the raw bundle export file in `gateway/raw-bundle.bundle`. It will put the sanitized bundle file in `gateway/sanitized-bundle.bundle`.
 
## Requiring Entities on Export
You can require entities to export by adding them to the `GatewayExportConfig`. 
For example, to force the export of:
* listen ports with name `public-port` and `internal-access`
* certificates: `finance`, `accounting`
* JDBC Connection `app-db`

Add the following to your `GatewayExportConfig`:
 ```groovy
 GatewayExportConfig {
    exportEntities = [
        listenPorts: [ "public-port", "internal-access" ],
        certificates: [ "finance", "accounting" ],
        jdbcConnections: [ "app-db" ]
    ]
 }
 ```
 
The following entities are available:
* [[Cassandra Connections|Entities: Cassandra Connections]]
* [[Encapsulated Assertions|Entities: Encapsulated Assertions]]
* [[Environment Properties|Entities: Environment Properties]]
* [[Identity Providers|Entities: Identity Providers]]
* [[JDBC Connections|Entities: JDBC Connections]]
* [[JMS Destinations|Entities: JMS Destinations]]
* [[Listen Ports|Entities: Listen Ports]]
* [[Policy Backed Services|Entities: Policy Backed Services]]
* [[Private Keys|Entities: Private Keys]]
* [[Scheduled Tasks|Entities: Scheduled Tasks]]
* [[Services|Entities: Services]]
* [[Static Properties|Entities: Static Properties]]
* [[Stored Passwords|Entities: Stored Passwords]]
* [[Trusted Certificates|Entities: Trusted Certificates]]

| * [[Cassandra Connections|Entities: Cassandra Connections]] * [[Encapsulated Assertions|Entities: Encapsulated Assertions]] * [[Environment Properties|Entities: Environment Properties]] * [[Identity Providers|Entities: Identity Providers]] * [[JDBC Connections|Entities: JDBC Connections]] * [[JMS Destinations|Entities: JMS Destinations]] * [[Listen Ports|Entities: Listen Ports]] | * [[Policy Backed Services|Entities: Policy Backed Services]] * [[Private Keys|Entities: Private Keys]] * [[Scheduled Tasks|Entities: Scheduled Tasks]] * [[Services|Entities: Services]] * [[Static Properties|Entities: Static Properties]] * [[Stored Passwords|Entities: Stored Passwords]] * [[Trusted Certificates|Entities: Trusted Certificates]] |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## Entities Not Exported
There are some default entities that are not exported unless they are explicitly listed in the exportEntities:

| Type          | Name          |
| ------------- |-------------  |
| Identity Provider | Internal Identity Provider |
| Private Key      | *ssl* or *SSL*      |  

## Secure Information Not Exported
Some values are sensitive, and by default the Gateway does not export them as plain text, they are exported encrypted.
However, only the Gateway has the ability to decrypt them, so to avoid exposure on encryption standards, those values are ignored and only the existence of the entity is exported.

| Type          | 
| ------------- |
| Stored Passwords | 
| Private Keys      | 

For these entities, the export task will only create a file with their names and other miscellaneous properties, but the actual values for them need to be specified when providing them as environment properties.
 
## Blacklist Characters Converted
There is a blacklist of characters for policy names that will be converted into "-" during export.

| Blacklist Characters |
| ------------- |
| < |
| > |
| : |
| " |
| / |
| \ |
| \| |
| ? |
| * |
| \0 or null |

As an example, expect a policy name like "example/:service/<name" to become "example-service-name". Any duplicates after conversion will return an error "Error -> Duplicate name found while exporting string with invalid characters: ".