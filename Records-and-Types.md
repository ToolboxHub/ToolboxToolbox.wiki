The ToolboxToolbox supports several types of toolbox like Git repositories, file downloads, local files, etc.  Here is a description of each type.

Each description contains a short explanation of the toolbox type, and the toolbox record fields that are important for that type.
 
# All Types
In general, you declare toolbox records using the `tbToolboxRecord()` function.  You pass name-value pairs to the function to fill in record fields.  For example:
```
>> record = tbToolboxRecord('name', 'sample-repo', 'type', 'git', 'url', 'https://github.com/ToolboxHub/sample-repo.git')
record = 
               flavor: ''
                 hook: ''
           importance: ''
    localHookTemplate: ''
                 name: 'sample-repo'
        pathPlacement: 'append'
            subfolder: ''
          toolboxRoot: ''
                 type: 'git'
               update: ''
                  url: 'https://github.com/ToolboxHub/sample-repo.git'
```

The following fields apply to all toolbox types.

| Field  | Default | Interpretation |
| --- | --- | --- |
| name  | '' | Distinguishes the record from others. |
| importance  | '' | If 'optional', allows this toolbox to fail to deploy without failing the whole deployment. |
| pathPlacement  | '' | Distinguishes the record from others. |
| toolboxRoot  | '' | Distinguishes the record from others. |
| hook  | '' | Distinguishes the record from others. |
| localHookTemplate  | '' | Distinguishes the record from others. |
