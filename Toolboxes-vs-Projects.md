ToolboxToolbox supports two kinds of configuration: "toolboxes", which are shared with the world via the [ToolboxRegistry](https://github.com/ToolboxHub/ToolboxRegistry), and "projects", which are intended for smaller groups but which still take advantage of ToolboxToolbox for dependency management and deployment.

This page is about the differences between toolboxes and projects, and how ToolboxToolbox is expected to support them.

# Toolboxes
Originally, ToolboxToolbox was focused on deploying shared toolboxes.  These are usually:
 - fairly stable
 - expected to be used by anyone in the world
 - deployed into a root [toolboxes](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/sampleStartup.m#L66) folder
 - known to the [ToolboxRegistry](https://github.com/ToolboxHub/ToolboxRegistry)
 - deployed as one-liners with [tbUse()](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/api/tbUse.m) or [tbDeployToolboxes()](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/api/tbDeployToolboxes.m)

## Toolbox Workflows

# Projects
ToolboxToolbox also supports projects that are not really shared toolboxes, but still want to use ToolboxToolbox to make them and their dependencies easier to deploy.  In contrast with toolboxes, projects are:
 - frequently revised, refactored, or works in progress
 - expected to be used by small groups who are "in the know"
 - deployed to a root [projects](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/sampleStartup.m#L74) folder outside the usual toolboxes folder.
 - not known to the ToolboxRegistry
 - obtained by hand using tools like Git, and then deployed in Matlab using [tbUseProject()](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/api/tbUseProject.m)

## Project Workflows
