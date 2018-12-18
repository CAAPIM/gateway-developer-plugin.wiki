Debugging the plugin requires both a Gateway develop project and the plugin running in IntelliJ.

In order to debug each task, the project has to be configured for each tasks individually. 
Configure a gradle config in IntelliJ like the following:
* Gradle project: gateway-developer-example
* Tasks: build
* VM options: -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5007
* Arguments: --stacktrace --rerun-tasks

Run this configuration initially to verify it runs successfully and open the port.

In the plugin, configure a remote configuration with the command line argument:
* -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5007

Run this configuration to verify that it connects to the socket.

All break points in the plugin will now triggered when executing the project.

