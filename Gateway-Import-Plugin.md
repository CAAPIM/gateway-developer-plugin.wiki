## Usage
The import plugin allow to install any bundle file to a currently running gateway.
It will pick the specified bundle as a parameter and invoke restman on target specified gateway.

## Specifying Gateway Import Connection Properties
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
