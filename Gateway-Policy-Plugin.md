For information about API Gateway Policy Plugin, see [TechDocs.](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/gateway-policy-plugin/1-0.html?)
<!---
##### Table of Contents  
- [What Gets Built](#what-gets-built)
- [Dealing with Environment Configuration](#dealing-with-environment-configuration)
- [Additional Gateway Developer Plugin Tasks](##Additional-Gateway-Developer-Plugin-Tasks)
- [Expected Source Directory Organization](#expected-source-directory-organization)
- [Adding Bundle Dependencies](#adding-bundle-dependencies)
- [Adding Assertion Dependencies](#adding-assertion-dependencies)
- [Customizing the Default Plugin Configuration](#customizing-the-default-plugin-configuration)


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

## Additional Gateway Developer Plugin Tasks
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

Policies within the dependency bundle can be overridden by local policies in the repository. 
As an example if there is a policy under 'my-bundle/my-bundle-extension' in the repository, it will take precedence over the policy in 'my-bundle'.

You can add dependencies on bundles produced by other modules within the same repo.
For example, PolicyFolder1 and PolicyFolder2 are 2 gradle modules and the module containing the below build.gradle file, has dependency on 'PolicyFolder1' and 'PolicyFolder2' bundles. 
```groovy
dependencies {
   bundle project(':PolicyFolder1')
   bundle project(':PolicyFolder2')
}
```

## Adding Assertion Dependencies
You can depend on other assertions by adding a dependency. For example:

- for modular assertions
```groovy
dependencies {
    modularassertion group: 'my-assertion', name: 'my-assertion', version: '1.0.00', ext: 'aar'
}
```
- for custom assertions
```groovy
dependencies {
    customassertion group: 'my-assertion', name: 'my-assertion', version: '1.0.00', ext: 'jar'
}
```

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
--->