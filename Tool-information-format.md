For each tool a tool developer provides a JSON file describing the tool on their webpage. The file contains essential information about the tool. The details of the format are described on this page. Example files can be found in the repository:
* [example for software tools](../tree/master/JSON/example/example.software.json)
* [example for database](../tree/master/JSON/example/example.database.json)
* [example for repositry](../tree/master/JSON/example/example.repository.json)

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
"last_update":"2019-05-13T20:49:31Z",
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
_The `last_update` is mandatory for a tool information object. The date is given in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format._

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

* The `grant` field provides the grant number.  
_The `grant` field is optional. The length of the field is restricted to 30 characters._

* The `url` field provides a link to the description of the grant. If the funding agency does not provide public descriptions or the grant number is not to be revealed the link can also point to the webpage of the funding agency.  
_The `url` field is mandatory._

* The `start` and `end` field provide the start and end date of the funding period.  
_The `start` and `end` field are mandatory. The dates are given in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. The Since only current funds should be listed the end data has to be in the future._

## Contact
The contact section consists of at least one entry with the details of a person to contact in case for inquiries about the tool.

```
...
"contact":[
    {
        "name":"Rene Ranzinger",
        "email":"rene@ccrc.uga.edu",
        "phone":"(+1)760-123-4567",
        "affiliation":"Complex Carbohydrate Research Center"
    }
],
...
```

* The `name` field provides the name of the contact person.  
_The `name` field is mandatory for a contact entry. The length of the field is restricted to 50 characters._

* The `email` field provides an email address to be used for contact.  
_The `email` field is mandatory for a contact entry. The length of the field is restricted to 50 characters._

* The `phone` field provides a contact phone number.  
_The `phone` field is optional. The length of the field is restricted to 20 characters. International phone format should be used._

* The `affiliation` field provides the name of the institution the contact person works with.  
_The `affiliation` field is optional. The length of the field is restricted to 50 characters._

## Keywords
The keyword list contains a series of string describing the tool and its functionality. The list of possible keywords is dictionary controlled and any other string will be ignored. The dictionary can be found in the [repository](../tree/master/dictionary/keyword.txt). To add a new keyword simply create a request [issue](../issues) in this repository. The keyword section is optional but its recommended to provide at least one keyword.

```
...
"keywords":[
    "mass spectrometry annotation",
    ...
],
...
```
## Source code
The source code section contains information about the accessibility of the source code. The section is mandatory.

```
...
"source_code":{
    "availability":"open",
    "url":"https://github.com/glygener",
    "license":{
        "name":"GNU General Public License version 2",
        "abbr":"GPLv3",
        "url":"https://www.gnu.org/licenses/gpl-3.0.en.html"
    }
}
...
```

* The `availability` field classifies if the source code can be accessed. Possible values are "open" (source code is freely available), "propriety" (source code is not available for the general public), and "request" (source code is available on request).  
_The `availability` field is mandatory._

* The `url` field provides the link to the source code if `availability` is set to "open".  
_The `url` field is optional but must be provided if availability is set to open._

* The `license` object provides information under which source code license the code is available. The object might be present even if `availibility` is set to "propriety" or "request". The object is of type [license](#license).  
_The `license` object is optional._

## Software
The software specific information applies for all software tools such as:
* Stand alone applications
* Web applications
* Web service APIs
* Scripts
* Program libraries

```
...
"software_type":"Stand alone application",
...
```

* The `software_type` field contains the type of software. Valid values are **Stand alone application**, **Web application**, **Web service API**, **Script**, or **Program library**.
_The `software_type` field is mandatory for all software tools._

## Database and repository
In this section the additional information related to databases and repositories is described.

```
"license_data":{
    "name":"Attribution-NonCommercial-NoDerivs 3.0 Unported",
    "abbr":"CC BY-NC-ND 3.0",
    "url":"https://creativecommons.org/licenses/by-nc-nd/3.0/deed.en_US"
},
"data":[
    {
        "type":"Glycan structures",
        "count":3000
    },
    ...
]       
```

* The `license_data` object provides information under which license the data is available. The object is of type [license](#license). Although this property is optional its discouraged to not provide a license. Not having a license created insecurity for the user since by default databases fall under copyright protection.  
_The `license_data` object is optional._

* The `data` object is a list of key values to indicated the amount of data present in the database. This list stores a number of [data](#data) values. It is not recommended to provide more than 3 values since consumers might ignore additional values.  
_The `data` object is optional._

## Data
A data object is used to provide a numerical value about the amount of data present in a database or repository.
```
...
{
    "type":"Glycan structures",
    "count":3000
}
...
```
* The `type` property specifies the type of numerical value (e.g. glycan structures, proteins, data sets). The list of possible keywords is dictionary controlled and any other string will be ignored. The dictionary can be found in the [repository](../tree/master/dictionary/data_type.txt). To add a new keyword simply create a request [issue](../issues) in this repository. The keyword section is optional but its recommended to provide at least one keyword.
_The `type` property is mandatory._

* The `count` property provides the numerical value for the type.  
_The `count` property is mandatory._

## License
A license object is used to provide information about the type of license used to provide the source code or the data of a tool.

```
...
"license":{
    "name":"GNU General Public License version 2",
    "abbr":"GPLv3",
    "url":"https://www.gnu.org/licenses/gpl-3.0.en.html"
}
...
```
* The `name` field provides the full name of the license.  
_The `name` field is mandatory and restricted to 50 characters._

* The `abbr` field provides the abbreviated name of the license.  
_The `abbr` field is optional. If present it is restricted to 15 characters._

* The `url` field provides a web link to a webpage with detailed information about the license.  
_The `url` field is mandatory._