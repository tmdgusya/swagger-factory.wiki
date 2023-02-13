### Summary

If your team already make rule about how to make api class format Then make api client class is annoying and repetitive work. This plugin help to reduce making api client class from some api docs.  

### Goals

1. Reduce the time spent making an API class by using API docs.
2. Support to some format
    - we currently support only feign client, but we may support other client format is in the next version


### Implement

```mermaid
sequenceDiagram
  Actor Client
  Client ->> Swagger : Get information of api documentation
  Swagger ->> Client : documentation info (json format)

  Client ->> Form: put documentation info (json format) and directory where files located in 
  Form ->> Application Layer: put documentation info
  Application Layer ->> Parser: parsing
  Parser ->> Application Layer: api meta data
  Application Layer ->> Formatter: from(docType)
  Formatter ->> Application Layer: Format
  Application Layer ->> Code Builder: build(format, metaData)
  Code Builder ->> Kotlin Poet: Builder(code).build()
  Kotlin Poet ->> Code Builder: file
  Code Builder ->> Application Layer: File
  Application Layer ->> Intellij API: makeFile
```