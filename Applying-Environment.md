#### Table of Contents
* [About Environments](#about-environments)
* [Providing Environment to the Gateway](#providing-environment-to-a-gateway)
* * [Using Environment Variables](#providing-environment-via-environment-variables)
* * [Using Files on Disk](#providing-environment-via-files-on-disk)
* [Providing Environment Using Gradle Configuration](#providing-environment-using-gradle-configuration)

# About Environments
When a deployment package is built it contains the behavior and static configurations to be applied to a Gateway. Because the configuration is static, you can think of it as code.
On the other hand, a deployment package does not contain any environment values because such values are non-static and dependent on the environment. For example, it would not contain the database credentials for a database because those would be different in different environments.

Types of environment-sensitive values include:
* global(cluster) properties
* context variables
* service properties
* JDBC connections
* JMS destinations
* listen ports
* identity providers
* passwords
* certificates
* private keys
* etc...

If your Gateway solution requires environment values, the need for them will be added to the deployment package but they will not have any values.

# Providing Environment to a Gateway
In General Environment can be providable in 3 ways.

1. Via Environment Variables
2. Via Files on Disk
> Both approaches are needed in order to support different platforms and docker environments.
3. Via build.gradle configuration parameters (to generate offline environment bundles only)

## Providing Environment via Environment Variables
The [third factor in building twelve-factor apps](https://12factor.net/config) talks about all configuration coming from environment.
This means giving values for the different environment properties above using Environment variables. 

### Usage
Our convention is that environment properties for the CA API Gateway are prefixed with `ENV.<TYPE>.`. Where `<TYPE>` is the type of environment property.

For example in order to set a global property pass an environment variable like so: `docker run -e ENV.PROPERTY.my-global-property='foo' caapim/gateway`

For more complex properties like Identity Providers. The property value can either be the traditional entity xml or the newer yml or json representation. The property key is prefixed with the entity type: `ENV.IDENTITY_PROVIDER.myLDAP`. For example:
```
ENV.IDENTITY_PROVIDER.myLDAP='{
                                 "type": "BIND_ONLY_LDAP",
                                 "properties": {
                                   "key1": "value1",
                                   "key2": "value2"
                                 },
                                 "identityProviderDetail": {
                                   "serverUrls": [
                                     "ldap://host:port",
                                     "ldap://host:port2"
                                   ],
                                   "useSslClientAuthentication": false,
                                   "bindPatternPrefix": "somePrefix",
                                   "bindPatternSuffix": "someSuffix"
                                 }
                               }'
```

There are also properties that are binary. Like in the case of private keys. These values will be passed as base64'd values. For example,
`ENV.PRIVATE_KEY.my-key='amFzaGRramFzZGphc2xrZGprbHNkamFzamRqZHM='` (not yet supported)

## Providing Environment via Files on Disk
Another way to provide environment is by providing it as files on disk. These will be in:
`/opt/SecureSpan/Gateway/node/default/etc/bootstrap/env`
In that directory can be the same configurations files as you would see in the `src/main/gateway/config` directory.

### Usage
For example, in order to provide a JDBC configuration you could mount the `jdbc-connections.yml` file to `/opt/SecureSpan/Gateway/node/default/etc/bootstrap/env/jdbc-connections.yml`

## Providing Environment using Both Methods
You can mix both methods to provide environment values. If you are using both methods and there is a value specified both from environment properties and in a configuration file the value from the environment properties will be preferred.

## Examples
See the following docker-compose file:
```yaml
version: '3.4'
services:
  gateway-dev:
    hostname: gateway-hostname
    image: caapim/gateway:9.4.00
    ports:
      - "8443:8443"
    volumes:
      - ./build/gateway/gateway-developer-example.gw7:/opt/docker/rc.d/gateway-developer-example.gw7
      - ./env/listen-ports.yml:/opt/SecureSpan/Gateway/node/default/etc/bootstrap/env/listen-ports.yml
    secrets:
      - source: passwords
        target: /opt/SecureSpan/Gateway/node/default/etc/bootstrap/env/stored-passwords.properties
    environment:
      ENV.CONTEXT_PROPERTY.message-variable: "docker A message Variable"
      ENV.PROPERTY.my-global-property: "docker global1"
      ENV.SERVICE_PROPERTY.db.type: "docker mongo"
      ENV.IDENTITY_PROVIDER.myLDAP: '{
                                 "type": "BIND_ONLY_LDAP",
                                 "properties": {
                                   "key1": "value1",
                                   "key2": "value2"
                                 },
                                 "identityProviderDetail": {
                                   "serverUrls": [
                                     "ldap://host:port",
                                     "ldap://host:port2"
                                   ],
                                   "useSslClientAuthentication": false,
                                   "bindPatternPrefix": "somePrefix",
                                   "bindPatternSuffix": "someSuffix"
                                 }
                               }'
secrets:
  passwords:
    file: ./docker/passwords.properties
```
## How it Works
When a container Gateway is started an Environment bundle is created from specified environment properties and available files on disk. 
Once the environment bundle is created the deployment bundles are scanned to make sure that all required environment is available in the environment bundle. 
If it is the gateway will start and load the environment bundle along with all the deployment bundles.

# Providing Environment using Gradle configuration
Another approach for the environment is to provide using gradle configuration specified into `build.gradle` file.
This method is intended to be used for generating 'offline' environment bundles that can be distributed and deployed to other Gateway form factors. 

## Example
See the following `build.gradle` section specifying `environmentConfig` into `GatewaySourceConfig`:
```groovy
GatewaySourceConfig {
    environmentConfig = [
            "PASSWORD.somePassword": "a_secure_password",
            "IDENTITY_PROVIDER.Your IDP": file("./src/main/gateway/config/identity-providers.yml"),
            "JDBC_CONNECTION.Your DB": file("./src/main/gateway/config/jdbc-connections.yml")
            "CERTIFICATE_FILE.certificate.pem": "-----BEGIN CERTIFICATE-----\n" +
                    "        YOUR CERTIFICATE CONTENT\n" +
                    "        -----END CERTIFICATE-----",
            "CERTIFICATE.certificate": "{\n" +
                    "        \"verifyHostname\": false,\n" +
                    "        \"trustedForSsl\": false,\n" +
                    "        \"trustedAsSamlAttestingEntity\": false,\n" +
                    "        \"trustAnchor\": false,\n" +
                    "        \"revocationCheckingEnabled\": false,\n" +
                    "        \"trustedForSigningClientCerts\": false,\n" +
                    "        \"trustedForSigningServerCerts\": false,\n" +
                    "        \"trustedAsSamlIssuer\": false\n" +
                    "      }"
    ]
}
```

The configuration follow the same format that is defined for each type of entity, and it may be specified directly into the gradle file, or refer a yaml or json file that contains the configuration.
When using files, the files doesn't have to contain only one entity, they can have multiple entity configurations and the required one will be loaded.

## Managing different environments
It's possible to modify the environment contained in the resulting generated bundle by setting various environment maps into gradle and choosing them with a project property.
For example:

```gradle
// configuration for the environment bundle generation
// profile 'test'
project.ext.set ("testEnvironmentInfo", ['PASSWORD.pets-db-password': 'temp', "JDBC_CONNECTION.pets-db": "{\n" +
        "\"driverClass\": \"com.l7tech.jdbc.mysql.MySQLDriver\",\n" +
        "\"jdbcUrl\": \"jdbc:mysql://localhost:3306/test\",\n" +
        "\"user\": \"admin\",\n" +
        "\"passwordRef\": \"pets-db-password\",\n" +
        "\"minimumPoolSize\": 3,\n" +
        "\"maximumPoolSize\": 15,\n" +
        "\"properties\": {\n" +
        "   \"EnableCancelTimeout\": \"true\"\n" +
        "}\n" +
        "}",
      "PROPERTY.gateway.log.levels":  "com.l7tech.server.policy.level = FINEST\n" +
              "com.hazelcast.level = OFF"])

// profile 'production'
project.ext.set ("productionEnvironmentInfo", ['PASSWORD.pets-db-password': '14Uzx2(C.>z196I', "ENV.JDBC_CONNECTION.pets-db": "{\n" +
        "\"driverClass\": \"com.l7tech.jdbc.mysql.MySQLDriver\",\n" +
        "\"jdbcUrl\": \"jdbc:mysql://database.production.com:3306/production\",\n" +
        "\"user\": \"admin\",\n" +
        "\"passwordRef\": \"pets-db-password\",\n" +
        "\"minimumPoolSize\": 3,\n" +
        "\"maximumPoolSize\": 15,\n" +
        "\"properties\": {\n" +
        "   \"EnableCancelTimeout\": \"true\"\n" +
        " }\n" +
        "}",
           "PROPERTY.gateway.log.levels":  "com.l7tech.server.policy.level = WARNING\n" +
                   "com.hazelcast.level = WARNING"])

GatewaySourceConfig {
    // pick the chosen environment type, or if null use test by default
    def environmentType = project.parent.properties['environmentType'] ?: 'test'
    // select the environment config for the specified environment
    environmentConfig = project.ext."${environmentType}EnvironmentInfo"
}
```

The snippet above we have two different maps of environment configurations, `testEnvironmentInfo` and `productionEnvironmentInfo` which have different contents each.
And in the `GatewaySourceConfig` section the `environmentConfig` is selected by loading the value of the property `environmentType` and appending to EnvironmentInfo to get the correct map.
The property `environmentType` can be specified by command line parameter as shown below:

```sh
./gradlew build import-bundle -PenvironmentType=test
./gradlew build import-bundle -PenvironmentType=production
```