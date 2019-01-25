# About
The Gateway developer plugin can be used to develop Gateway configuration.

# Usage
In order to use this plugin add the following you your gradle file:

```groovy
plugins {
    // the plus sign makes gradle pull always the latest version of the plugins
    id "com.ca.apim.gateway.gateway-developer-plugin" version "0.6.+"
    id "com.ca.apim.gateway.gateway-export-plugin" version "0.6.+"
}

repositories {
    // This is needed in order to get dependencies for the environment 
    // creator application that is bundled in the gw7 file.
    mavenCentral()
}

// The Gateway Export Config is needed by the gateway-export plugin in order to export from a gateway
GatewayExportConfig {
    folderPath = '/my-solution-folder'
}

// The Gateway Connection Config is required if setting mentioned in main [build.gradle](https://github.com/ca-api-gateway-examples/gateway-developer-example/blob/master/build.gradle) is not applicable to this folder.
GatewayConnection {
    url = 'https://<gateway-host>:8443/restman'
}
```

After this is added run `./gradlew build` in order to build a bundle and deployment package from a gateway solution located in `src/main/Gateway`. 
The build will result in a deployment bundle and a deployment package in `build/gateway`.
Run `gradle export` in order to export a gateway solution into `src/main/Gateway`.

# Gateway Developer Plugin
## What gets built
### Deployment Bundle
The deployment bundle is a bundle that contains the policies and other deployment artifact in the `src/main/Gateway`. 
This bundle can be referred to a a dependency in other solutions.

### Deployment Package
The deployment package is a gw7 file that contains the deployment bundle as well as all it's dependencies. 
This can be deployed to a Gateway to add this solution to the Gateway. 
Note that only one deployment package can be deployed to a gateway.

### Hierarchy of Artifacts
In order to better understand the relationship between different files and artifacts consider the following comparison to Java:

* `Policy` file **≈** `java` file
  * The policy files that are found in `src/main/Gateway/policy` folder are akin to java files. Policy files are the code that tells the gateway what to do when processing a massage. Policy files can refer to other policy files using `<L7p:Include>` or `<L7p:Encapsulated>`.
* `Item` xml within *bundle* xml **≈** `class` file
  * When you run `./gradlew build` the *policy* files get *compiled* into `<l7:Item>` sections in a *bundle*. These sections in a *bundle* are akin to `class` files. They are *compiled* versions of the *policy* files that are *linked* to the other *policies* that they refer to.
* `bundle` file **≈** `jar` file
  * A `bundle` file is akin to a `jar` file. It is a single file that contains all the compiled *policy* files. It can be deployed to a Gateway but it will not run unless you also deploy all of the dependent *bundles*.
* `gw7` file **≈** `fat jar` file
  * A `fat jar` is a *jar* file that also contains all the dependent *jars*. Similarly, a `gw7` file is a single file that contains the built *bundle* as well as all the *bundles* that it depends on. It is meant to be a single file that can be deployed to a Gateway in order to completely configure it.

## Dealing with Environment Configuration
For more information on environment see [Applying Environment](Applying-Environment).

## Gateway Developer Plugin additional Tasks
The plugin adds the following tasks:

### build-bundle
This builds a Gateway configuration bundle from the source located in `src/main/Gateway`. This bundle can be used as a dependency bundle for another gateway solution. The built bundle is available in: `build/gateway/bundle`.

### package-gw7
This builds a Gateway deployment package from the source located in `src/main/Gateway`. The deployment package will also contain any dependent bundles as well as instructions on how to apply environment configuration to the bundles. The built deployment package is available in: `build/gateway`

### build-environment-bundle
This builds a Gateway environment bundle from the configurations specified in the `build.gradle` file. It also triggers the `build-bundle` task so the resultant bundle is created with the proper environment required for the solution. This bundle can be used to import the whole configuration into other types of Gateway deployments (i.e. appliances). The built bundle is available in: `build/gateway/bundle`.

### build-full-bundle
This builds a Gateway full bundle, which is the resulting bundle joining all dependency bundles, all solution bundles and the environment bundle generated from the configurations specified in the `build.gradle` file. It also triggers the `build-bundle` task so the resultant bundle is created with the proper environment required for the solution. This bundle can be used to import the whole configuration into other types of Gateway deployments (i.e. appliances). The built bundle is available in: `build/gateway/bundle`.

## Expected Source Directory Organization
The Gateway solution directory (`src/main/Gateway` by default) expects the following organization:

* Gateway Solutions Directory
  * `config`
    * [services.yml - Services Configuration](./Entities:-Services)
    * [encass.yml - Encapsulated Assertions Configuration](./Entities:-Encapsulated-Assertions)
    * [policy-backed-services.yml - Policy Backed Services Configuration](./Entities:-Policy-Backed-Services)
    * [listen-ports.yml - Listen Ports Configuration](./Entities:-Listen-Ports)
    * [static.properties - Static Properties Configuration](./Entities:-Static-Properties)
    * [env.properties - Environment Properties Configuration](./Entities:-Environment-Properties)
    * [stored-passwords.properties - Stored Passwords Configuration](./Entities:-Stored-Passwords)
    * [jdbc-connections.yml- JDBC Connections Configuration](./Entities:-JDBC-Connections)
    * [trusted-certs.yml - Trusted Certificates Configuration](./Entities:-Trusted-Certificates)
    * [cassandra-connections.yml - Cassandra Connections Configuration](./Entities:-Cassandra-Connections)
    * [scheduled-tasks.yml - Scheduled Tasks Configuration](./Entities:-Scheduled-Tasks)
    * [jms-destinations.yml - Jms Destinations Configuration](./Entities:-Jms-Destinations)

  * `policy`
    * The policy folder contains the different policies that are available. It can contain may subdirectories to help organize the policy.

## Adding Bundle Dependencies
You can depend on other bundles by adding a dependency. For example:
```groovy
dependencies {
    bundle group: 'my-bundle', name: 'my-bundle', version: '1.0.00', ext: 'bundle'
}
```
The above will add a dependency on a bundle called 'my-bundle'. With this added you can reference encapsulated assertions and policies from the dependent bundles. 
Note that the `ext: 'bundle'` is required to specify that the bundle file extension is `.bundle` 

## Customizing the Default Plugin Configuration
You can customize the source solution directory location and the location to put the built bundle file by setting the `GatewaySourceConfig`. For example:
```groovy
GatewaySourceConfig {
    solutionDir = new File("export/gateway/solution")
    builtBundleDir = new File("gateway")
    environmentConfig = [
    ]
    builtEnvironmentBundleDir = new File("gateway_environment")
}
```
The above will make the solution directory `export/gateway/solution` and will put the built bundle file in `gateway` directory.

You can also set the environment configuration in the `GatewaySourceConfig`. This is intended to be used for building offline environment bundles. Please see [Applying Environment](Applying-Environment) section for more details.

And if the build-environment-bundle or build-full-bundle tasks were triggered, the resulting bundle will be placed on `gateway_environment` directory.

```groovy
GatewaySourceConfig {
    environmentConfig = [ 
       // list of environment variables and its values
    ]
}
```

# Gateway Export Plugin

## Specifying Gateway Export and Gateway Connection Properties
In order to export from a gateway you need to specify Gateway Export properties and Gateway connection properties. Below is a complete GatewayExportConfig and GatewayConnection configuration. At a minimum you currently need to provide the `folderPath` and the `url`. If the `userName` and `userPass` are not specified they are defaulted to `admin` and `password` respectively.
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

## Using the Gateway Developer Plugin
The plugin adds the following tasks:

### export-raw
This will export a bundle from the gateway using the configuration from the GatewayConnection. It will save the exported bundle to: `build/gateway/<project-name>.raw.bundle`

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
* clusterProperties
* identityProviders
* jdbcConnections
* listenPorts
* privateKeys
* passwords
* certificates
* cassandraConnections
* scheduledTasks
* jmsDestinations

## Entities Not Exported
There are some default entities that are not exported unless they are explicitly listed in the exportEntities:

| Type          | Name          |
| ------------- |-------------  |
| Identity Provider | Internal Identity Provider |
| Private Key      | *ssl* or *SSL*      |  

## Operating Systems

The plugins are designed to have the same behaviour and produce the same results in any operating system.
However, configuration files that refer to path names (currently policies, services and encapsulated assertions) have to specify the path using unix-like path separator `/`. 

Also it's a good practice enforcing line separator to CR (carriage return) to avoid Windows line separator being two characters (CR+LF). This is possible using a `.gitattributes` file in the repository root.