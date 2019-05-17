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
On the top level the JSON consists of a list of [(tool information objects](#tool-information-object). That allows multiple tools to be described within the same file. This aspect has advantages for websites or web portals that provide multiple tools but do not want to maintain individual files for each tool. Examples of such websites are:
* [RINGS portal at SOKA university](http://rings.t.soka.ac.jp)
* [ExPASy - SIB Bioinformatics Resource Portal](https://www.expasy.org/)

However both solutions (one file for multiple tools on the same domain; or one file for each tool) are valid.

## Tool information object
The tools information object describes a single tool and its information. The individual information pieces are described in the following sub-chapters.


### General information
```
...
"name":"Tool name",
"version":"1.0b",
"description":"A short description of the tool.",
"webpage":"http://some-url.org",
...
```
