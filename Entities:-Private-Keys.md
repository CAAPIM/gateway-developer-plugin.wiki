This is a file containing the basic information for private keys that are available in the gateway.
The private keys configuration file is expected to be in the `config` directory. It should be either `private-keys.yml` or `private-keys.json`.

## Loading private keys

The private key file has to follow some rules:
1. The file is expected to be in the `config/privateKeys` directory
2. The key file should be in PKCS #12 format and have the .p12 extension
3. The file should have the same name as the private key config
4. The file should only contain information for one private key, along with its certificate. The private key and certificate stored in the file should have the same name of the private key configuration.
     
For example, in the given yaml file below. A file called private-key-demo.p12 should be in the `config/privateKeys` directory   
```yaml
  private-key-demo:
     algorithm: "RSA"
     keyPassword: ""
```
The above example will create one private key:
* with name: `private-key-demo`
* keyPassword: it's the password of the key and will be used to open the p12 file and import into the Gateway
          
The same JSON representation would look like:
```json
{
  "private-key-demo" : { 
     "algorithm": "RSA", 
     "keyPassword": "" 
  }
}
```

# Environment
Private key configuration is environment configuration. It is not added to a deployment bundle and must be specified as environment.
In order to do so you can set an environment property with the name: `ENV.PRIVATE_KEY.<name>` where `<name>` is the name of the Private key.
Additionally, it is mandatory that the folder containing the private key files is mounted to the container in the following path: `/opt/SecureSpan/Gateway/node/default/etc/bootstrap/env/privateKeys`. This is required for the environment configuration to load the p12 files into the Gateway.

## Examples
YAML:
```
ENV.PRIVATE_KEY.my-key=: |-
        algorithm: RSA
        keyPassword: ''
```
JSON:
```
ENV.PRIVATE_KEY.my-key='{ "algorithm": "RSA", "keyPassword": "" }'
```
This will create a private key called `my-key`.
In addition, add a volume or a secret mapping to the docker-compose file pointing to the folder where the `my-key.p12` file is located.
Example:
```
volumes:
   ./config/privateKeys:/opt/SecureSpan/Gateway/node/default/etc/bootstrap/env/privateKeys
```
Or
```
services:
  gateway:
  ...
  secrets:
    - source: privateKeys
      target: /opt/SecureSpan/Gateway/node/default/etc/bootstrap/env/privateKeys
...
secrets:
  privateKeys:
    file: ./config/privateKeys
```