This is a file containing the JMS Destinations that are available in the gateway.
The JMS Destination configuration file is expected to be in the `config` directory. It should be either `jms-destinations.yml` or `jms-destinations.json`.

An example `jms-destinations.yml` file would look like:
```yaml
  my-jms-dest:
  TODO
```

The above example will create one JMS Destination:
* TODO 

          
The same JSON representation would look like:
```json
{
  "my-jms-dest" : {TODO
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
ENV.JMS_DESTINATION.my-jms-dest='{TODO
                                 }'
```
This will create a JMS Destination  `my-jms-dest`.