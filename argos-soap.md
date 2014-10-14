###Authentication
Either set your credentials on the command line
```sh
$ argos-soap --operation=getPlatformList --username=myusername --password=mypassword`
```  
Or set environmental variables `ARGOS_SOAP_USERNAME` and `ARGOS_SOAP_PASSWORD`

### Data
**XML**
  [`$ argos-soap --operation=getXml`](https://github.com/npolar/argos-ruby/blob/master/spec/argos/_soap/getXml.xml)

**JSON**
  [`$ argos-soap --operation=getXml --format=json`](https://github.com/npolar/argos-ruby/blob/master/spec/argos/_soap/getXml.json)

**KML**
  `$ argos-soap --operation=getKml` > [getKml.xml](https://github.com/npolar/argos-ruby/blob/master/spec/argos/_soap/getKml.xml)
  
**CSV**
  `$ argos-soap --operation=getCsv --format=text` > [getCsv.csv](https://github.com/npolar/argos-ruby/blob/master/spec/argos/_soap/getCsv.csv)

### More
**Select program(s)**
```sh
$ argos-soap --operation getXml --programNumber 9660
```

```sh
**Select platformId(s)**
$ argos-soap --operation getXml --platformId 81308
```

**List operations**
The ``argos-soap`` command supports the full list of operations supported by the SOAP web service.
```sh
$ argos-soap --operations
```
```json
["getCsv","getStreamXml","getKml","getXml","getXsd","getPlatformList","getObsCsv","getObsXml"]
``