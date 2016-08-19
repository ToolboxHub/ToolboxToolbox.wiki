The ToolboxToolbox supports several types of toolbox like Git repositories, file downloads, local files, etc.  Here is a description of each type.

Each description contains a short explanation of the toolbox type, and the toolbox record fields that are important for that type.
 
# All Types
In general, you can declare toolbox records using the `tbToolboxRecord()` function.  You can pass name-value pairs to the function to fill in record fields.  For example:
```
>> record = tbToolboxRecord('name', 'sample-repo', ...
    'type', 'git', ...
    'url', 'https://github.com/ToolboxHub/sample-repo.git')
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
| name  | '' | Unique name for this toolbox. |
| importance  | '' | If 'optional', allows this toolbox to fail without failing the whole deployment. |
| update  | '' | If 'never', this toolbox will be obtained when missing but not automatically updated. |
| pathPlacement  | 'append' | If 'append', add to the bottom of the Matlab path.  If 'prepend' add to the top. |
| toolboxRoot  | '' | If supplied, where to put this toolbox instead of the usual toolbox folder. |
| hook  | '' | Matlab command to `eval()` after deploying this toolbox. |
| localHookTemplate  | '' | Path to script within the toolbox to copy to the user's local hook folder. |

# Git
Toolboxes with type 'git' use [Git](https://git-scm.com/) to obtain a toolbox (git clone) and keep it updated (git pull).

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | Url where the Git repository can be cloned. |
| flavor  | '' | Optional Git branch, tag, or commit id to checkout after cloning, instead of master. |

# webget
Toolboxes with type 'webget' use Matlab's `[websave()](http://www.mathworks.com/help/matlab/ref/websave.html)` function to download a file from the web.  If the file is a zip file, it will be expanded automatically.

The behavior is the same when obtaining or updating this type of toolbox -- just (re)download it.  To prevent extra downloads, use `update`=`never`.

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | Url where the file can be downloaded. |

# local

# installed

# docker

# include

# Custom Class Name
