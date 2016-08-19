You can extend the ToolboxToolbox to support additional types of toolbox by implementing a new subclass of the 
[TbToolboxStrategy](https://github.com/ToolboxHub/ToolboxToolbox/blob/master/strategies/TbToolboxStrategy.m) class.  See the current [strategy implementations](https://github.com/ToolboxHub/ToolboxToolbox/tree/master/strategies) for inspiration.

# Using Your Custom Class
Once you have written your custom strategy, you can refer to it from toolbox records using the name of the class.  See [Toolbox-Records-and-Types](https://github.com/ToolboxHub/ToolboxToolbox/wiki/Toolbox-Records-and-Types#custom-class-name).
