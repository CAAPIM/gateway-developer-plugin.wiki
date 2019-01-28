This is a file containing the JMS Destinations that are available in the gateway.
The JMS Destination configuration file is expected to be in the `config` directory. It should be either `jms-destinations.yml` or `jms-destinations.json`.

An example `jms-destinations.yml` file would look like:
```yaml
jms-destination-demo:
  providerType: "TIBCO EMS"
  initialContextFactoryClassName: "com.tibco.tibjms.naming.TibjmsInitialContextFactory"
  jndiUrl: "tibjmsnaming://machinename:7222"
  jndiUsername: "jndi-username"
  jndiPasswordRef: "jndi-password"
  jndiProperties:
    some-name: "some-value"
  destinationType: "QUEUE"
  connectionFactoryName: "qcf-name"
  destinationName: "destination-name"
  destinationUsername: "dest-user"
  destinationPasswordRef: "dest-password"
  outboundDetail:
    replyType: "AUTOMATIC"
    messageFormat: "AUTOMATIC"
    poolingType: "SESSION"
    template: false
  additionalProperties:
    com.tibco.tibjms.ssl.enable_verify_host: "com.l7tech.server.jms.prop.boolean.true"
    com.tibco.tibjms.ssl.auth_only: "com.l7tech.server.jms.prop.boolean.true"
    com.tibco.tibjms.naming.ssl_enable_verify_host: "com.l7tech.server.jms.prop.boolean.true"
    com.tibco.tibjms.ssl.trusted_certs: "com.l7tech.server.jms.prop.trustedcert.listx509"
    com.tibco.tibjms.ssl.enable_verify_hostname: "com.l7tech.server.jms.prop.boolean.true"
    com.tibco.tibjms.naming.ssl_enable_verify_hostname: "com.l7tech.server.jms.prop.boolean.true"
    com.tibco.tibjms.naming.security_protocol: "ssl"
    com.tibco.tibjms.naming.ssl_trusted_certs: "com.l7tech.server.jms.prop.trustedcert.listx509"
    com.tibco.tibjms.naming.ssl_auth_only: "com.l7tech.server.jms.prop.boolean.true"
    com.l7tech.server.jms.prop.customizer.class: "com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer"
```

The above example will create one JMS Destination:
* TODO 

          
The same JSON representation would look like:
```json
{
  "jms-destination-demo" : {
    "providerType" : "TIBCO EMS",
    "initialContextFactoryClassName" : "com.tibco.tibjms.naming.TibjmsInitialContextFactory",
    "jndiUrl" : "tibjmsnaming://machinename:7222",
    "jndiUsername" : "jndi-username",
    "jndiPasswordRef" : "jndi-password",
    "jndiProperties" : {
      "some-name" : "some-value"
    },
    "destinationType" : "QUEUE",
    "connectionFactoryName" : "qcf-name",
    "destinationName" : "destination-name",
    "destinationUsername" : "dest-user",
    "destinationPasswordRef" : "dest-password",
    "outboundDetail" : {
      "replyType" : "AUTOMATIC",
      "messageFormat" : "AUTOMATIC",
      "poolingType" : "SESSION",
      "template" : false
    },
    "additionalProperties" : {
      "com.tibco.tibjms.ssl.enable_verify_host" : "com.l7tech.server.jms.prop.boolean.true",
      "com.tibco.tibjms.ssl.auth_only" : "com.l7tech.server.jms.prop.boolean.true",
      "com.tibco.tibjms.naming.ssl_enable_verify_host" : "com.l7tech.server.jms.prop.boolean.true",
      "com.tibco.tibjms.ssl.trusted_certs" : "com.l7tech.server.jms.prop.trustedcert.listx509",
      "com.tibco.tibjms.ssl.enable_verify_hostname" : "com.l7tech.server.jms.prop.boolean.true",
      "com.tibco.tibjms.naming.ssl_enable_verify_hostname" : "com.l7tech.server.jms.prop.boolean.true",
      "com.tibco.tibjms.naming.security_protocol" : "ssl",
      "com.tibco.tibjms.naming.ssl_trusted_certs" : "com.l7tech.server.jms.prop.trustedcert.listx509",
      "com.tibco.tibjms.naming.ssl_auth_only" : "com.l7tech.server.jms.prop.boolean.true",
      "com.l7tech.server.jms.prop.customizer.class" : "com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer"
    }
  }
}
```

| Property | Value | Description |
--- | --- | ---| 
providerType | "WebSphere MQ over LDAP", "TIBCO EMS" | Omit this property for Generic type. |
destinationType | "QUEUE", "TOPIC" | |
InboundDetail | | |
OutboundDetail | | |
additionalProperties | | |

# Environment
JMS Destination configuration is environment configuration. It is not added to a deployment bundle and must be specified as environment.
In order to do so you can set an environment property with the name: `ENV.JMS_DESTINATION.<name>` where `<name>` is the name of the JMS Destination.

## Examples
```
ENV.JMS_DESTINATION.jms-destination-demo: '{
                                             "providerType" : "TIBCO EMS",
                                             "initialContextFactoryClassName" : "com.tibco.tibjms.naming.TibjmsInitialContextFactory",
                                             "jndiUrl" : "tibjmsnaming://machinename:7222",
                                             "jndiUsername" : "jndi-username",
                                             "jndiPasswordRef" : "jndi-password",
                                             "jndiProperties" : {
                                               "some-name" : "some-value"
                                             },
                                             "destinationType" : "QUEUE",
                                             "connectionFactoryName" : "qcf-name",
                                             "destinationName" : "destination-name",
                                             "destinationUsername" : "dest-user",
                                             "destinationPasswordRef" : "dest-password",
                                             "outboundDetail" : {
                                               "replyType" : "AUTOMATIC",
                                               "messageFormat" : "AUTOMATIC",
                                               "poolingType" : "SESSION",
                                               "template" : false
                                             },
                                             "additionalProperties" : {
                                               "com.tibco.tibjms.ssl.enable_verify_host" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.tibco.tibjms.ssl.auth_only" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.tibco.tibjms.naming.ssl_enable_verify_host" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.tibco.tibjms.ssl.trusted_certs" : "com.l7tech.server.jms.prop.trustedcert.listx509",
                                               "com.tibco.tibjms.ssl.enable_verify_hostname" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.tibco.tibjms.naming.ssl_enable_verify_hostname" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.tibco.tibjms.naming.security_protocol" : "ssl",
                                               "com.tibco.tibjms.naming.ssl_trusted_certs" : "com.l7tech.server.jms.prop.trustedcert.listx509",
                                               "com.tibco.tibjms.naming.ssl_auth_only" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.l7tech.server.jms.prop.customizer.class" : "com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer"
                                             }
                                           }'
```
This will create a JMS Destination  `my-jms-dest`.