`{
    "SourceFiles" : [
        {
            "SourceFileLocation" : {
                "Path" : "Users/samuellock/Documents/GitHub/uMedeor/devops/aws/cloudscripts/cloudformation_stacks/${Sub0}/base.json",
                "PathSubs" : {
                    "Sub0" : {
                        "Type" : "Parameter",
                        "Value" : "Application"
                    }
                }
            },
            "SourceFileRoot" : "$",
            "DestinationFileContent" : "$"
        },
        {
            "SourceFileLocation" : {
                "Path" : "Users/samuellock/Documents/GitHub/uMedeor/devops/aws/cloudscripts/cloudformation_stacks/${Sub0}/**/base_resources/*_base_resource.json",
                "PathSubs" : {
                    "Sub0" : {
                        "Type" : "Parameter",
                        "Value" : "Application"
                    }
                }
            },
            "SourceFileRoot" : "$",
            "DestinationFileContent" : "$.Resources"
        }
    ],
    "DestinationFile" : {
        "DestinationFileLocation" : {
            "Path" : "Users/samuellock/Documents/GitHub/uMedeor/devops/aws/cloudscripts/output/${Sub0}.json",
            "PathSubs" : {
                "Sub0" : {
                    "Type" : "Parameter",
                    "Value" : "Application"
                }
            }
        }
    }
}`

# SourceFiles
# SourceFile
## SourceFileLocation
## SourceFileRoot
## DestinationFileContent

# DestinationFile
## DestinationFileLocation

#FileLocation
## Path
## PathSubs
