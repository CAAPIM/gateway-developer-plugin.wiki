For information about API Gateway Policy Plugin, see [TechDocs.](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/gateway-policy-plugin/1-0.html?)
<!---

Note: The [import plugin](https://github.com/CAAPIM/gateway-developer-plugin/tree/master/gateway-import-plugin) is not available for [beta-release](https://github.com/CAAPIM/APIM-Gateway-Developer-Tools#about-the-beta-release) users. Availability to be announced. 

##### Table of Contents  
- [Setting Gateway Import Connection Properties](#setting-gateway-import-connection-properties)
- [Using the Gateway Import Plugin](#using-the-gateway-import-plugin)
- [Sample](#sample)

The import plugin allow to install any bundle file to a currently running gateway.
It will pick the specified bundle as a parameter and invoke restman on target specified gateway.

## Setting Gateway Import Connection Properties
In order to import bundles to a gateway you need to specify Gateway Import Connection Properties. Below is a complete GatewayImportConnection configuration. Nothing is mandatory, so if not specified, all configurations have default values. The defaults are shown below.
```gradle
GatewayConnection {
    url = 'https://localhost:8443/restman'
    userName = 'admin'
    userPass = 'password'
}
```

## Using the Gateway Import Plugin
The plugin adds the following task:

### import-bundle
This will import a bundle file into the gateway specified using the configuration from the GatewayImportConnection. 
This task need to have its input manually specified:
```gradle
project.afterEvaluate {
    tasks.getByName("import-bundle").importFile = file(<path to your file>)
}
```

Another possible option is combine the import bundle with any other task that outputs a file.
Here is an example, setting the `importFile` as the `outputBundle` from the gateway-developer-plugin build-full-bundle task.
```gradle
project.afterEvaluate {
    tasks.getByName("import-bundle").importFile = tasks.getByName("build-full-bundle").outputBundle
}
```

## Sample

This [link](https://github.com/ca-api-gateway-examples/gateway-developer-example/blob/master/deployment/build.gradle) point to an example of usage mixing the import task with the environment configuration. In this example, it's possible to see usage for building a bundle, applying environment and uploading to an existing gateway instance.
--->