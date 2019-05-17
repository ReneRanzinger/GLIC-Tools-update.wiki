For each tool a tool developer provides a JSON file describing the tool on their webpage. The file contains essential information about the tool. The details of the format are described on this page. Example files can be found in the repository:
* [example for software tools](../tree/master/JSON/example.software.json)
* [example for database](../tree/master/JSON/example.database.json)
* [example for repositry](../tree/master/JSON/example.repository.json)

## JSON format
```
[  
    { /* Tool information object */ }  
    ...  
]
```
On the top level the JSON consists of a list of [tool information objects](#tool-information-object). That allows multiple tools to be described within the same file. This aspect has advantages for websites or web portals that provide multiple tools but do not want to maintain individual files for each tool. Examples of such websites are:
* [RINGS portal at SOKA university](http://rings.t.soka.ac.jp)
* [ExPASy - SIB Bioinformatics Resource Portal](https://www.expasy.org/)

However both solutions (one file for multiple tools on the same domain; or one file for each tool) are valid.

## Tool information object
The tools information object describes a single tool and its information. The individual information pieces are described in the following sub-chapters. There is a list of [basic information](#basic-information), [funding list](#funding), [keywords](#keywords), [contact details](#contact-details) and [source code accessibility](#source-code). In addition there are information that are specific to [software tools](#software) and [databases/repositories](#database-and-repository).

### Basic information
```
...
"tool_type":"software",
"name":"Tool name",
"version":"1.0b",
"description":"A short description of the tool.",
"webpage":"http://some-url.org",
"last_updage":"2019-05-13T20:49:31Z",
...
```
* The `tool_type` specifies what kind of tool is described in a tool information object. There are three possible values: software, database and repository.  
_The `tool_type` is mandatory for a tool information object. Tools with missing type or an unknown type value will be ignored._

* The `name` contains the name of the software.  
_The `name` is mandatory for a tool information object. The length is restricted to 30 characters._

* The `version` provides the version number of the tool that can be found on the specified webpage. If the webpage provides several versions (e.g. several version of a software for download) the latest version should be given.  
_The `version` is optional. The length is restricted to 20 characters._

* The `description` contains an extended description of the software and its functionality.  
_The `description` is optional. The length is restricted to 1000 characters. Also note that no HTML or other markup is allowed._

* The `webpage` is a URL that points to the tool. This can either be the homepage of the web database or repository or the webpage of the tool. A link to a source code repository (e.g. GitHub) is valid as well.  
_The `webpage` is mandatory for a tool information object. The webpage should have the same domain as the JSON file with the tool information._

* The `last_update` field contains the date of the last change. In case of a software tool this would be the release date. In case of a web database or repository the last date and entry was added or modified.  
_The `last_update` is mandatory for a tool information object. The data is given in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)._

## Funding
The funding section of the tool information object provides a list of grants used to fund the work on the project. Please note that only ongoing funding should be listed. Each tool can provide a complete list of all previous funding on their webpage. If the tool is currently not supported by funding the `funding` section is missing in the JSON file.

```
...
"funding":[
  {
    "agency":"NIGMS",
    "grant":"8P41GM103490",
    "url":"https://projectreporter.nih.gov/project_info_description.cfm?projectnumber=8P41GM103490-10",
    "start":"2019-05-01T20:49:31Z",
    "end":"2021-05-30T20:49:31Z"
  }
],
...
```
* The `agency` provides the name of the funding agency providing the funds.  
_The `agency` field is mandatory for a funding entry. The length of the field is restricted to 30 characters._