The **data file merge (dfm)** config file defines a set of rules for how you'd like to merge your data files. The file itself has the following structure:

```json5
{
  "SourceFiles": [
    "<SourceFile>",
    "<SourceFile>",
    "<SourceFile>",
    ...
  ],
  "DestinationFile": "<DestinationFile>"
}
```

The merging will occur in the order of the `SourceFiles` list from `SourceFiles[0]` to `SourceFiles[n]`.

## SourceFile

A source file object contains all the information needed for **dfm** to extract data from one or more data files at a given node:

```json5
{
  "SourceFileLocation": <FileLocation>,
  "SourceFileRoot": <string>,
  "DestinationFileContent": <string>
}
```

### SourceFile.SourceFileLocation

A [FileLocation](#filelocation) object that points to one or more local source files for the merge.

See [FileLocation](#filelocation).

### SourceFile.SourceFileRoot

A string following [json-path](https://github.com/json-path/JsonPath) dollar-notation syntax. The [json-path](https://github.com/json-path/JsonPath) points to the node to treat as the root node when extracting data from the source file(s). I.E everything is copied from that node's children recursively to the destination file.

### SourceFile.DestinationFileContent

A string following [json-path](https://github.com/json-path/JsonPath) dollar-notation syntax. The [json-path](https://github.com/json-path/JsonPath) points to the node to treat as the root node when merging extracted source data into the destination file.

## DestinationFile

A destination file object contains all the information needed for **dfm** to know what file to merge the source data into:

```json5
{
  "DestinationFileLocation": <FileLocation>
}
```

### DestinationFile.DestinationFileLocation

A [FileLocation](#filelocation) object that points to **one** destination file for the merge. Currently only supports merging to one file. If the file exists, the merge **will** preserve the existing data within it. **dfm** does not allow data to be overwritten. An error will be thrown. **dfm** supports writing to a brand new file, so the destination file does not need to exist already.

See [FileLocation](#filelocation).

## FileLocation

A file location object contains all the information needed to identify one or more files on your local file system:

```json5
{
  "Path": "<string>",
  "PathSubs": <dict> // (optional)
}
```

### FileLocation.Path

`Path` is string containing a complete local path to one or more files. E.g `/foo/bar.py` The string supports [pathlib syntax](https://docs.python.org/3/library/pathlib.html) so the following can also be used:

* Asterisk wildcarding: e.g:
  * `/foo/*.py` would find `/foo/bar.py` and `/foo/baz.py`
  * `/*/bar.py` would find `/foo/bar.py` and `/baz/bar.py`
* Double asterisk wildcarding: e.g:
  * `/**/bar.py` would find `/foo/bar.py` and `/foo/baz/bar.py`

In addition you can also use [Substitutions](#filelocationpathsubs-optional) placeholders which will be substituted when searching for paths. These use the `${<key>}` syntax and the value of `<key>` will correspond to a key from [PathSub](#filelocationpathsubs-optional).

For example, the configuration below would provide the path `/foo/hello/world.json`:

```json5
{
  "Path": "/foo/${Bar}/${Baz}.json",
  "PathSubs": {
    "Bar": {
      "Type": "Literal",
      "Value": "hello",
    },
    "Baz": {
      "Type": "Literal",
      "Value": "world",
    }
  }
}
```

### FileLocation.PathSubs (Optional)

An object who's key represent a string to replace in the corresponding [Path](#filelocationpath). The value to substitute in is determined in the following order:

1. Initial substitution value is determined using the [Type](#filelocationpathsubstype) and [Value](#filelocationpathsubsvalue) keys.
1. This value is optionally passed into a regex query and a capture group is extracted if the [Regex](#filelocationpathsubsregex-optional) key is present.
1. This capture group value is optionally converted to a new naming convention  if the [NamingConvention](#filelocationpathsubsnamingconvention-optional) key is present.

```json5
{
  "Sub1": {
    "Type": "<string>",
    "Value": "<string>",
    "Regex": Regex, // (optional)
    "NamingConvention": "<string>" // (optional)
  },
  "SubN...": ...
}
```

#### FileLocation.PathSubs.Type

The type of substitution to make. It can be one of the following:

* `Literal`: Will literally substitute `Value` into the string.
* `Parameter`: Will substitute in the value of the parameter with the key name `Value`. See [CLI Usage](/ServerlessSam/data-file-merge/wiki/Usage#as-a-cli-tool) for more information regarding parameters.
* `Key` (Not supported yet): TBC
* `Content` (Not supported yet): TBC

#### FileLocation.PathSubs.Value

The value is a string which will be used as part of the logic for the corresponding [substitution type](#filelocationpathsubstype).

#### FileLocation.PathSubs.Regex (Optional)

The presence of a `Regex` key will execute a regex query against the current substitution value candidate. A particular named or un-named capture group value is then selected.

```json5
{
  "Expression": "<string>",
  "CaptureGroup": StringOrInt
}
```

#### FileLocation.PathSubs.Regex.Expression

A regex expression to query a string against. It must contain named or un-named capture groups.

#### FileLocation.PathSubs.Regex.CaptureGroup

The name of the capture group to extract the value from. This can be the string name of a named capture group or the index of an un-named capture group.

### FileLocation.PathSubs.NamingConvention (Optional)

An optional parameter which will convert from one established naming convention to another. The value must be of the form `FromXToY` where the supported conventions are:

* camelCase
* PascalCase
* snake_case
* UPPERCASE
* lowercase

e.g `FromCamelToUpper` or `FromPacalToSnake`

---

## Examples

Below are several example directory structures, contexts, configurations, and results.

### Example 1

A generic example.

#### Directory Structure

```plain
/example1
│
└───folder1
│   │   file011.json
│   │   file012.json
│   │
│   └───subfolder1
│       │   file111.json
│       │   file112.json
│   
└───folder2
```

#### Source Files' Content

Each file contains the key `ThisFileIsCalled` and it's value is the file name:

```json5
{
  "ThisFileIsCalled": "fileXXX"
}
```

#### Config file

```json5
{
  "SourceFiles": [
    {
      "SourceFileLocation": {
        "Path": "/folder1/**.json"
      },
      "SourceFileRoot": "$.ThisFileIsCalled",
      "DestinationFileContent": "$.FileNames"
    }
  ],
  "DestinationFile": {
    "DestinationFileLocation": {
      "Path": "/folder2/filenames.json"
    }
  }
}
```

#### Outcome

The contents of `/folder2/filenames.json` would become:

```json5
{
  "FileNames": [
    "file011",
    "file012",
    "file111",
    "file112"
  ]
}
```

### Example 2

Merging different source files to different nodes in the destination file.

#### Directory Structure

```plain
/example1
│
└───folder1
│   │   file011.json
│   │   file012.json
│   │
│   └───subfolder1
│       │   file111.json
│       │   file112.json
│   
└───folder2
```

#### Source Files' Content

Each file contains the key `ThisFileIsCalled` and it's value is the file name:

```json5
{
  "ThisFileIsCalled": "fileXXX"
}
```

#### Config file

```json5
{
  "SourceFiles": [
    {
      "SourceFileLocation": {
        "Path": "/folder1/*.json"
      },
      "SourceFileRoot": "$.ThisFileIsCalled",
      "DestinationFileContent": "$.FileNames"
    },
    {
      "SourceFileLocation": {
        "Path": "/folder1/subfolder1/*.json"
      },
      "SourceFileRoot": "$.ThisFileIsCalled",
      "DestinationFileContent": "$.NestedFileNames"
    }
  ],
  "DestinationFile": {
    "DestinationFileLocation": {
      "Path": "/folder2/filenames.json"
    }
  }
}
```

#### Outcome

The contents of `/folder2/filenames.json` would become:

```json5
{
  "FileNames": [
    "file011",
    "file012"
  ],
  "NestedFileNames": [
    "file111",
    "file112"
  ]
}
```

### Example 3

Using parameters, naming convention converters and regex.

#### Directory Structure

```plain
/example1
│
└───folder1
│   │   file011.json
│   │   file012.json
│   │
│   └───subfolder1
│       │   file111.json
│       │   file112.json
│   
└───folder2
```

#### Source Files' Content

Each file contains the key `ThisFileIsCalled` and it's value is the file name:

```json5
{
  "ThisFileIsCalled": "fileXXX"
}
```

#### Config file

```json5
{
  "SourceFiles": [
    {
      "SourceFileLocation": {
        "Path": "/folder${FolderNumber}/*.json",
        "PathSubs": {
          "FolderNumber": {
            "Type": "Literal",
            "Value": "1"
          }
        }
      },
      "SourceFileRoot": "$.ThisFileIsCalled",
      "DestinationFileContent": "$.FileNames"
    },
    {
      "SourceFileLocation": {
        "Path": "/folder${FolderNumber}/${SubFolderPrefix}folder${FolderNumber}/*.json",
        "PathSubs": {
          "FolderNumber": {
            "Type": "Literal",
            "Value": "1-2-345-once-i-caught-a-fish-alive",
            "Regex": {
              "Expression": "[^-]+?(?=-)",
              "CaptureGroup": 0
            }
          },
          "SubFolderPrefix": {
            "Type": "Parameter",
            "Value": "Prefix",
            "NamingConvention": "FromPascalToLower"
          }
        }
      },
      "SourceFileRoot": "$.ThisFileIsCalled",
      "DestinationFileContent": "$.FileNames"
    }
  ],
  "DestinationFile": {
    "DestinationFileLocation": {
      "Path": "/folder2/filenames.json"
    }
  }
}
```

#### Outcome

When using the following parameters (see [CLI Usage](/ServerlessSam/data-file-merge/wiki/Usage#as-a-cli-tool) if you are unfamiliar with **dfm**'s parameters:

```json5
{
  "Prefix": "Sub"
}
```

The contents of `/folder2/filenames.json` would become:

```json5
{
  "FileNames": [
    "file011",
    "file012"
  ],
  "NestedFileNames": [
    "file111",
    "file112"
  ]
}
```

### Example 4

An AWS CloudFormation example

#### Directory Structure

```plain
/my-app-iac
└───resources
│   └───ec2
│   │    └───vpc
│   │    │    └───vpc.json
│   │    └───subnet
│   │    │    └───publicSubnet.json
│   │    │    └───privateSubnet.json
│   │    └───instance
│   │    │    └───my-app-server.json
│   └───iam
│        └───role 
│   │    │    └───my-app-server-role.json
│   └───s3
│        └───bucket
│   │    │    └───my-app-bucket.json
│   │    │
└───resourceless-template.json
```

#### Source Files' Content

Each resource file contains a dictionary that defines an AWS Cloudformation Resource:

```json5
{
  "DfmVpc": {
    "Type": "AWS::EC2::VPC",
    "Properties": {
      "CidrBlock": "10.0.0.0/20",
      "EnableDnsHostnames": true,
      "EnableDnsSupport": true
    }
  }
}
```

The `resourceless-template.json` file is an AWS CloudFormation template needing resources to populate it:

```json5
{
  "AWSTemplateFormatVersion":"2010-09-09",
  "Description":"This is an example template for data-file-merge",
  "Resources":{},
  "Outputs":{}
}
```

#### Config File

```json5
{
  "SourceFiles": [
    {
      "SourceFileLocation": {
        "Path": "/my-app-iac/resourceless-template.json"
      },
      "SourceFileRoot": "$",
      "DestinationFileContent": "$"
    },
    {
      "SourceFileLocation": {
        "Path": "/my-app-iac/resources/**/*.json"
      },
      "SourceFileRoot": "$",
      "DestinationFileContent": "$.Resources"
    }
  ],
  "DestinationFile": {
    "DestinationFileLocation": {
      "Path": "/my-app-iac/complete-template.json"
    }
  }
}
```

#### Outcome

A fully functioning CloudFormation template is created at `/my-app-iac/complete-template.json` with the following content:

```json5
{
  "AWSTemplateFormatVersion":"2010-09-09",
  "Description":"This is an example template for data-file-merge",
  "Resources":{
    "DfmVpc": {
      "Type": "AWS::EC2::VPC",
      "Properties": {
        "CidrBlock": "10.0.0.0/20",
        "EnableDnsHostnames": true,
        "EnableDnsSupport": true
      }
    },
    ...
  },
  "Outputs":{}
}
```
