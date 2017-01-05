ToolboxToolbox supports two kinds of configuration: "toolboxes", which are shared with the world via the [ToolboxRegistry](https://github.com/ToolboxHub/ToolboxRegistry), and "projects", which are intended for smaller groups but still want to take advantage of ToolboxToolbox.

This page is about the differences between toolboxes and projects, and how ToolboxToolbox is expected to work with them.

Work in progress...

# Toolboxes
Currently, ToolboxToolbox is aimed at deploying shared toolboxes.  These are usually:
 - fairly stable
 - expected to be used by anyone
 - deployed into a root "toolboxes" folder
 - known to the ToolboxRegistry
 - deployed as one-liners with `tbUse()` or `tbDeployToolboxes()`

## Toolbox Workflows


# Projects
It would also be useful to support "projects", which may depend on shared toolboxes, but are developed and used a bit differently.  In this context, a project might be:
 - frequently revised, refactored, work in progress
 - expected to be used by one person or small groups who are "in the know"
 - deployed to folders outside the root "toolboxes" folder
 - not known to the ToolboxRegistry
 - deployed using means other than or in addition to `tbUse()` and `tbDeployToolboxes()`

## Project Workflows
