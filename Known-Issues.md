# Known Issues

## Multiple l7:Resource elements found when exporting

If there is the following message while running export task:
`FAILURE: Build failed with an exception. 

* What went wrong: 
Execution failed for task ':export'. 
> Multiple l7:Resource elements found`

there are unsupported SOAP services inside the folder that is being exported.
Unsupported SOAP services state for:
* Gateway Management Service (/wsman)
* Services with WSDL **and** XSD definitions

### Workaround
* Move any unsupported service out of the desired folder so the export task does not attempt to export it.