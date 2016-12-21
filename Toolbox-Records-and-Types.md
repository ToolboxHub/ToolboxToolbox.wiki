The ToolboxToolbox supports several types of toolbox like Git repositories, file downloads, local files, etc.  Here is a description of each type.

Each description contains a short explanation of the toolbox type, and the toolbox record fields that are important for that type.
 
# All Types
In general, you can declare toolbox records using the `tbToolboxRecord()` function.  You can pass name-value pairs to the function to fill in record fields.  For example:
```
>> record = tbToolboxRecord( ...
    'name', 'sample-repo', ...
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
| subfolder  | '' | Optional folder or cell array of folders within the toolbox to be added to the Matlab path, instead of the whole toolbox. |
| toolboxRoot  | '' | Optional local path, where to put this toolbox instead of the usual toolbox folder. |
| hook  | '' | Matlab command to `eval()` after deploying this toolbox. |
| localHookTemplate  | '' | Path to script within the toolbox to copy to the user's local hook folder and run each time the toolbox is deployed. |

# git
Toolbox records with type **'git'** use [Git](https://git-scm.com/) to obtain a toolbox (git clone) and keep it updated (git pull).

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | Url where the Git repository can be cloned. |
| flavor  | '' | Optional Git branch, tag, or commit id to checkout after cloning, instead of master. |

# svn
Toolbox records with type **'svn'** use [Subversion](https://subversion.apache.org/) to obtain a toolbox (svn checkout) and keep it updated (svn update).

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | Url where the Svn repository can be checked out. |
| flavor  | '' | Optional Svn revision to check out and update. |
| subfolder  | '' | Optional subfolder to add to path, especially `trunk`, `branches`, etc.. |

# webget
Toolbox records with type **'webget'** use Matlab's [`websave()`](http://www.mathworks.com/help/matlab/ref/websave.html) function to download a file from the web.  If the file is a zip file, it will be expanded automatically.

The behavior is the same when obtaining or updating this type of toolbox -- just (re)download it.  To prevent extra downloads, use 
```
tbToolboxRecord('update', 'never', ... )
```

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | Url where the file can be downloaded. |

# local
Toolbox records with type **'local'** point to folders on the local file system.  These don't need to be obtained or updated, but they will be added to the Matlab path.

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | `file://` Url or local file path where the toolbox is located. |

# installed
Toolboxes with type **'installed'** point to installed [Matlab toolboxes](http://www.mathworks.com/products/), for example "Image Processing Toolbox" or "Parallel Computing Toolbox".  These don't need to be obtained or updated, but they will be added to the Matlab path.

You can use the Toolbox toolbox to select which installed Matlab toolboxes you want to use.  This is a nice way to communicate to others which Matlab toolboxes your code depends on.

To make your deployments predictable, you can remove all installed Matlab toolboxes from the path when you deploy a configuration.  For example:
```
tbUse('sample-repo', 'reset', 'no-matlab');
```

| Field  | Default | Interpretation |
| --- | --- | --- |
| name  | '' | Name of a Matlab installed toolbox folder, like 'images'.  See [`toolboxdir()`](http://www.mathworks.com/help/matlab/ref/toolboxdir.html). |

# docker
Toolbox records with type **'docker'** point to [Docker](https://www.docker.com/) images on [DockerHub](https://hub.docker.com/).  These can be obtained and updated but won't be added to the Matlab path.

| Field  | Default | Interpretation |
| --- | --- | --- |
| url  | '' | DockerHub path for the image, like "ninjaben/archiva-docker" or "ubuntu". |
| flavor  | '' | The tag of the image, like "latest" or "16.04". |

# include
Toolbox records with type **'include'** point to other toolbox configuration JSON files.  They are not themselves obtained, updated, or added to the Matlab path.

Instead, the indicated files will be loaded with `tbReadConfig()`, so that records stored in the JSON can be deployed.  This allows toolbox configurations to build on each other without duplicating information.

Records may indicate JSON files using the `url` field.  Alternatively, records my omit the `url`, in which case the ToolboxHub [ToolboxRegistry](https://github.com/ToolboxHub/ToolboxRegistry) will be searched for a configuration file based on the record's `name` field.

| Field  | Default | Interpretation |
| --- | --- | --- |
| name  | '' | Name used to search the ToolboxRegistry for JSON. |
| url  | '' | Optional Url or local file path where a JSON configuration file is located. |

# native
Toolbox records with type **'native'** check for native system dependencies, such as shared libraries that are installed by apt-get, homebrew, etc.  ToolboxToolbox can't actually install these dependencies, but it is still useful to declare and document these dependencies as part of the configuration struct/JSON.  It is also useful to "fail fast" and print a constructive message at deployment time, instead of waiting for an obscure error to crop up later on.

Checking for native dependencies works by supplying the name of a function in the toolbox record `hook` field.  This function should be added to the Matlab path by another toolbox record in the same configuration.  It must be safe to call this function multiple times without side-effects.  It must take no arguments.  It must behave like this:
 - check whether the native dependency is present, using appropriate calls to functions like `ispc()`, `ismac()`, `isunix()`, `system()`, etc.
 - on success, return a friendly message indicating that the dependency was found
 - on failure, throw an `error()` with a message that gives the user useful links and/or advice about how to obtain the missing dependency

| Field  | Default | Interpretation |
| --- | --- | --- |
| name  | '' | Name of the system dependency or library, for example "openexr". |
| hook  | '' | Name of a function to call to check for the dependency and return a message or throw an error. |

# Custom Class Name
You can extend the ToolboxToolbox to support additional types of toolbox by writing a subclass of the `TbToolboxStrategy` class.  See [[Custom-Toolbox-Strategies]].

To use your custom toolbox type, use the name of your class as the toolbox record type.  For example:
```
tbToolboxRecord('type', 'MyCustomToolboxStrategy', ... )
```
