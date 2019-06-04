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
    com.l7tech.server.jms.prop.queue.ssgKeyAlias: "key2"
    com.tibco.tibjms.naming.ssl_enable_verify_hostname: "com.l7tech.server.jms.prop.boolean.true"
    com.l7tech.server.jms.prop.jndi.ssgKeyAlias: "key1"
    com.tibco.tibjms.naming.security_protocol: "ssl"
    com.tibco.tibjms.naming.ssl_trusted_certs: "com.l7tech.server.jms.prop.trustedcert.listx509"
    com.tibco.tibjms.naming.ssl_auth_only: "com.l7tech.server.jms.prop.boolean.true"
    com.l7tech.server.jms.prop.customizer.class: "com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer"
```

The above example will create one outbound TIBCO EMS JMS Destination.
          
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
      "com.l7tech.server.jms.prop.queue.ssgKeyAlias" : "key2",
      "com.tibco.tibjms.naming.ssl_enable_verify_hostname" : "com.l7tech.server.jms.prop.boolean.true",
      "com.l7tech.server.jms.prop.jndi.ssgKeyAlias" : "key1",
      "com.tibco.tibjms.naming.security_protocol" : "ssl",
      "com.tibco.tibjms.naming.ssl_trusted_certs" : "com.l7tech.server.jms.prop.trustedcert.listx509",
      "com.tibco.tibjms.naming.ssl_auth_only" : "com.l7tech.server.jms.prop.boolean.true",
      "com.l7tech.server.jms.prop.customizer.class" : "com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer"
    }
  }
}
```

| Property | Values | Description |
--- | --- | ---|
providerType | "WebSphere MQ over LDAP", "TIBCO EMS", WebLogic JMS | Optional. Required when not using "Generic JMS" type. |
initialContextFactoryClassName | String | Required |
jndiUrl | String | Required |
jndiUsername | String | Optional |
jndiPasswordRef | Reference to a stored password (see [Stored Passwords documentation](./Entities:-Stored-Passwords)) | Optional |
jndiPassword | Plaintext password. | Optional |
jndiProperties | key value pairs. | Optional |
destinationType | "QUEUE", "TOPIC" | Required |
connectionFactoryName | String | Required |
destinationName | String | Required |
destinationUsername | String | Optional |
destinationPasswordRef | Reference to a stored password (see [Stored Passwords documentation](./Entities:-Stored-Passwords)) | Optional |
destinationPassword | Plaintext password | Optional |
inboundDetail | See [inbounddetail](#inbounddetail) | Required for inbound JMS destination |
outboundDetail | See [outboundDetail](#outboundDetail) | Required for outbound JMS destination |
additionalProperties | See [WebSphere MQ over LDAP](#websphere-mq-over-ldap) and [TIBCO EMS](#tibco-ems) | Optional |

## inboundDetail
| Property | Values | Description |
--- | --- | ---|
acknowledgeType | ON_TAKE, ON_COMPLETION | Required |
replyType | AUTOMATIC, NO_REPLY, SPECIFIED_QUEUE | Required |
replyToQueueName | String | Required if `replyType` is `SPECIFIED_QUEUE` |
useRequestCorrelationId | Boolean. Set to true to set Response CorrelationID from Request's MessageID. Set to false to copy CorrelationID from Request to Response. | Required if `replyType` is `AUTOMATIC` or `SPECIFIED_QUEUE`. |
serviceResolutionSettings | See [serviceResolutionSettings](#serviceResolutionSettings) | Optional |
failureQueueName | String | Optional. Applicable only when `acknowledgeType` is set to `ON_COMPLETION`. |
numOfConsumerConnections | Integer | Optional |
maxMessageSizeBytes | Integer. 0 for unlimited. | Optional |

### serviceResolutionSettings
| Property | Values | Description |
--- | --- | ---|
serviceRef | Reference to a service (see [Services documentation](./Entities:-Services)) | Optional |
soapActionMessagePropertyName | String | Optional |
contentTypeSource | String. Set to "FREE_FORM" specify content type. Set to "JMS_PROPERTY" to get content type from JMS property. | Optional | 
contentType | String | Required if `contentTypeSource` is set. Content type (ie. text/xml; charset=utf-8) or JMS property. |

## outboundDetail
| Property | Values | Description |
--- | --- | ---|
replyType | AUTOMATIC, NO_REPLY, SPECIFIED_QUEUE | Required |
replyToQueueName | String | Required if `replyType` is `SPECIFIED_QUEUE` |
useRequestCorrelationId | Boolean. Set to true to expect receiver to copy Request MessageID to Response CorrelationID. Set to false to generate new CorrelationID for Request. | Required if `replyType` is `SPECIFIED_QUEUE`. |
messageFormat | AUTOMATIC, BYTES, TEXT | Required |
poolingType | SESSION, CONNECTION | Required |
sessionPoolingSettings | See [sessionPoolingSettings](#sessionPoolingSettings) | Optional. Set this property to override system defaults. |
connectionPoolingSettings | See [connectionPoolingSettings](#connectionPoolingSettings) | Optional. Set this property to override system defaults. |
template | Boolean. true or false | Required |

### sessionPoolingSettings
| Property | Value | Description |
--- | --- | ---|
size | Integer | Optional |
maxIdle | Integer | Optional |
maxWaitMs | Integer | Optional |

### connectionPoolingSettings
| Property | Value | Description |
--- | --- | ---|
size | Integer | Optional |
minIdle | Integer | Optional |
maxWaitMs | Integer | Optional |

## WebSphere MQ over LDAP
The following properties can be added to `additionalProperties` to configure `WebSphere MQ over LDAP` JMS provider.

| Property | Value | Description |
--- | --- | ---|
com.l7tech.server.jms.prop.customizer.class | com.l7tech.server.transport.jms.prov.MQSeriesCustomizer | Destination - Use SSL. |
com.l7tech.server.jms.prop.queue.useClientAuth | "true" or "false" | Destination - Use Client Authentication. |
com.l7tech.server.jms.prop.queue.ssgKeyAlias | Reference to a private key (see [Private Keys documentation](./Entities:-Private-Keys)) | If using Default SSL key, do not include this property. |

## TIBCO EMS
The following properties can be added to `additionalProperties` to configure `TIBCO EMS` JMS provider.

| Property | Value | Description |
--- | --- | ---|
com.tibco.tibjms.naming.security_protocol | ssl | JNDI - Use SSL |
com.tibco.tibjms.naming.ssl_auth_only| com.l7tech.server.jms.prop.boolean.true | JNDI - Use SSL for authentication only |
com.tibco.tibjms.naming.ssl_enable_verify_host | com.l7tech.server.jms.prop.boolean.true | JNDI - Verify server certificate (using trusted certificate store) |
com.tibco.tibjms.naming.ssl_trusted_certs | com.l7tech.server.jms.prop.trustedcert.listx509 | JNDI - Verify server certificate (using trusted certificate store) |
com.tibco.tibjms.naming.ssl_enable_verify_hostname | com.l7tech.server.jms.prop.boolean.true | JNDI - Verify that common name in server certificate matches connected hostname |
com.l7tech.server.jms.prop.jndi.ssgKeyAlias | Reference to a private key (see [Private Keys documentation](./Entities:-Private-Keys)) | JNDI - Supply digital certificate for client authentication |
| com.l7tech.server.jms.prop.customizer.class | com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer | Destination - Use SSL |
| com.tibco.tibjms.ssl.auth_only | com.l7tech.server.jms.prop.boolean.true | Destination - Use SSL for authentication only |
| com.tibco.tibjms.ssl.enable_verify_host | com.l7tech.server.jms.prop.boolean.true | Destination - Verify server certificate (using trusted certificate store) |
| com.tibco.tibjms.ssl.trusted_certs | com.l7tech.server.jms.prop.trustedcert.listx509  | Destination - Verify server certificate (using trusted certificate store) |
| com.tibco.tibjms.ssl.enable_verify_hostname | com.l7tech.server.jms.prop.boolean.true | Destination - Verify that common name in server certificate matches connected hostname |
| com.l7tech.server.jms.prop.queue.ssgKeyAlias | Reference to a private key (see [Private Keys documentation](./Entities:-Private-Keys)) | Destination - Supply digital certificate for client authentication |

# Environment
JMS Destination configuration is environment configuration. It is not added to a deployment bundle and must be specified as environment.
In order to do so you can set an environment property with the name: `ENV.JMS_DESTINATION.<name>` where `<name>` is the name of the JMS Destination.

## Examples
YAML:
```
      ENV.JMS_DESTINATION.jms-destination-demo: |-
        providerType: TIBCO EMS
        initialContextFactoryClassName: com.tibco.tibjms.naming.TibjmsInitialContextFactory
        jndiUrl: tibjmsnaming://machinename:7222
        jndiUsername: jndi-username
        jndiPasswordRef: jndi-password
        jndiProperties:
          some-name: some-value
        destinationType: QUEUE
        connectionFactoryName: qcf-name
        destinationName: destination-name
        destinationUsername: dest-user
        destinationPasswordRef: dest-password
        outboundDetail:
          replyType: AUTOMATIC
          messageFormat: AUTOMATIC
          poolingType: SESSION
          template: false
        additionalProperties:
          com.tibco.tibjms.ssl.enable_verify_host: com.l7tech.server.jms.prop.boolean.true
          com.tibco.tibjms.ssl.auth_only: com.l7tech.server.jms.prop.boolean.true
          com.tibco.tibjms.naming.ssl_enable_verify_host: com.l7tech.server.jms.prop.boolean.true
          com.tibco.tibjms.ssl.trusted_certs: com.l7tech.server.jms.prop.trustedcert.listx509
          com.tibco.tibjms.ssl.enable_verify_hostname: com.l7tech.server.jms.prop.boolean.true
          com.l7tech.server.jms.prop.queue.ssgKeyAlias: key2
          com.tibco.tibjms.naming.ssl_enable_verify_hostname: com.l7tech.server.jms.prop.boolean.true
          com.l7tech.server.jms.prop.jndi.ssgKeyAlias: key1
          com.tibco.tibjms.naming.security_protocol: ssl
          com.tibco.tibjms.naming.ssl_trusted_certs: com.l7tech.server.jms.prop.trustedcert.listx509
          com.tibco.tibjms.naming.ssl_auth_only: com.l7tech.server.jms.prop.boolean.true
          com.l7tech.server.jms.prop.customizer.class: com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer
```
JSON:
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
                                               "com.l7tech.server.jms.prop.queue.ssgKeyAlias" : "key2",
                                               "com.tibco.tibjms.naming.ssl_enable_verify_hostname" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.l7tech.server.jms.prop.jndi.ssgKeyAlias" : "key1",
                                               "com.tibco.tibjms.naming.security_protocol" : "ssl",
                                               "com.tibco.tibjms.naming.ssl_trusted_certs" : "com.l7tech.server.jms.prop.trustedcert.listx509",
                                               "com.tibco.tibjms.naming.ssl_auth_only" : "com.l7tech.server.jms.prop.boolean.true",
                                               "com.l7tech.server.jms.prop.customizer.class" : "com.l7tech.server.transport.jms.prov.TibcoConnectionFactoryCustomizer"
                                             }
                                           }'
```
This will create a JMS Destination  `jms-destination-demo`.