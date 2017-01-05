ToolboxToolbox supports two kinds of configuration: "toolboxes", which are shared with the world via the [ToolboxRegistry](https://github.com/ToolboxHub/ToolboxRegistry), and "projects", which are intended for smaller groups but which still take advantage of ToolboxToolbox for dependency management and deployment.

This page is about the differences between toolboxes and projects, and how ToolboxToolbox aims to support them.

# Toolboxes
Originally, ToolboxToolbox was focused on deploying shared toolboxes.  These are usually:
 - fairly stable
 - expected to be used by anyone in the world
 - expected to be re-used as components in various larger works
 - deployed into a root [toolboxes](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/sampleStartup.m#L66) folder
 - known to the [ToolboxRegistry](https://github.com/ToolboxHub/ToolboxRegistry)
 - deployed as one-liners with [tbUse()](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/api/tbUse.m) or [tbDeployToolboxes()](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/api/tbDeployToolboxes.m)

## Toolbox Workflows

# Projects
ToolboxToolbox also supports "projects", which are not "toolboxes" in the sense of being reusable components, but which still want to use ToolboxToolbox for dependency management and deployment.

In contrast with toolboxes, projects may be:
 - frequently revised, refactored, or works in progress
 - expected to be used by small groups who are "in the know"
 - not expected to be re-used within larger works
 - deployed to a root [projects](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/sampleStartup.m#L74) folder which is separate from the usual toolboxes folder.
 - not known to the ToolboxRegistry
 - obtained by hand using tools like Git, and then deployed in Matlab using [tbUseProject()](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/api/tbUseProject.m)

## Project Workflows
