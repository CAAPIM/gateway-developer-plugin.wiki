For information about API Gateway Policy Plugin, see [TechDocs.](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/gateway-policy-plugin/1-0.html?)
<!---
##### Table of Contents  
- [About This Wiki](#about-this-wiki)
- [Dive Deeper](#dive-deeper)
- [Disclaimer](#disclaimer)
- [Getting Started](#getting-started)

# About This Wiki
[![Maven Central](https://img.shields.io/maven-central/v/com.ca.apim.gateway/gateway-developer-plugin.svg)](https://search.maven.org/artifact/com.ca.apim.gateway/gateway-developer-plugin)
[![Gradle Plugin](https://img.shields.io/maven-metadata/v/https/plugins.gradle.org/m2/com/ca/apim/gateway/gateway-developer-plugin/com.ca.apim.gateway.gateway-developer-plugin.gradle.plugin/maven-metadata.xml.svg?label=gradle-plugin)](https://plugins.gradle.org/plugin/com.ca.apim.gateway.gateway-developer-plugin)

The Gateway Developer plugin is part of the Gateway Developer suite of open source tools developed by CA Technologies to help policy development teams manage the full cycle of policy development. It is offered as an alternative to the existing Gateway Migration Utility (GMU) tool and is designed to optimize a GitOps-centric Continuous Integration and Continuous Development (CI/CD) workflow.

Using the plugins allow you to realize the following benefits:
* All Gateway configuration shall be stored in a Version Control System (VCS), allowing multiple policy developers to collaborate and revise, push and pull policy artifacts (including configurations) like code.
* Enables policy developers to create build packages with all the required configurations to run a solution in the Gateway.
* Ensures that configurations can be applied across different environments (e.g., development, testing or production) so that the Gateway solution can behave consistently regardless of environment.

## Dive Deeper

Refer to the following wiki pages for more details on the configurations and functionalities for each of the tools in the CA Gateway Developer tool set:

### [Developer Plugin](Gateway-Developer-Plugin)
### [Export Plugin](Gateway-Export-Plugin)
### [Import Plugin](Gateway-Import-Plugin)

And don't forget to use the Table of Contents on the right-hand side to navigate the wiki. Stay tuned for more content!

## Disclaimer
The plugins described in this GitHub repo and wiki are in still beta phase. Please use with caution and support will be provided on a best-effort basis.
Bug reports are welcome and much appreciated, please add into this repository [issues](https://github.com/ca-api-gateway/gateway-developer-plugin/issues) section.

# Getting Started
We recommend that you give the Developer plugin a try first. In order to use this plugin add the following to your gradle file:

```groovy
plugins {
    // the plus sign makes gradle pull always the latest version of the plugins
    id "com.ca.apim.gateway.gateway-developer-plugin" version "0.8.+"
    id "com.ca.apim.gateway.gateway-export-plugin" version "0.8.+"
    id "com.ca.apim.gateway.gateway-import-plugin" version "0.8.+"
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
--->