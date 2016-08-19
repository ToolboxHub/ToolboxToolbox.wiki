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
| subfolder  | '' | Optional folder inside the toolbox to be added to the Matlab path, instead of the whole toolbox. |
| toolboxRoot  | '' | Optional local path, where to put this toolbox instead of the usual toolbox folder. |
| hook  | '' | Matlab command to `eval()` after deploying this toolbox. |
| localHookTemplate  | '' | Path to script within the toolbox to copy to the user's local hook folder. |

# git
Toolboxes with type 'git' use [Git](https://git-scm.com/) to obtain a toolbox (git clone) and keep it updated (git pull).

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | Url where the Git repository can be cloned. |
| flavor  | '' | Optional Git branch, tag, or commit id to checkout after cloning, instead of master. |

# webget
Toolboxes with type 'webget' use Matlab's [`websave()`](http://www.mathworks.com/help/matlab/ref/websave.html) function to download a file from the web.  If the file is a zip file, it will be expanded automatically.

The behavior is the same when obtaining or updating this type of toolbox -- just (re)download it.  To prevent extra downloads, use `'update', 'never'`.

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | Url where the file can be downloaded. |

# local
Toolboxes of type 'local' point to folders on the local file system.  These don't need to be obtained or updated, but they will be added to the Matlab path.

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | `file://` Url or local file path where the toolbox is located. |

# installed
Toolboxes of type 'installed' point to installed [Matlab toolboxes](http://www.mathworks.com/products/), for example "Image Processing Toolbox" or "Parallel Computing Toolbox".  These don't need to be obtained or updated, but they will be added to the Matlab path.

You can use the Toolbox toolbox to select which installed Matlab toolboxes you want to use.  This is a nice way to communicate to others which Matlab toolboxes your code depends on.

To make your deployments predictable, you can remove all installed Matlab toolboxes from the path when you deploy a configuration.  For example:
```
tbUse('sample-repo', 'reset', 'no-matlab');
```

| Field  | Default | Interpretation |
| --- | --- | --- |
| name  | '' | Name of a Matlab installed toolbox folder, like 'images'.  See [`toolboxdir()`](http://www.mathworks.com/help/matlab/ref/toolboxdir.html). |

# docker

# include

# Custom Class Name
