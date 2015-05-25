this is a very WIP - current formats servers POC purposes and it will definitively change. Any suggestion/bugs are welcomed!

the basic concept should look like:
``` yaml
config_item:  
  description:
  environmet:
    - global_var: value
  changes:
    - module:
      environment:
        - module_var: value
    - operation: operation args
```
where:  
**config_item** - basic object which should contain atomic change for image  
**description** - user friendly description of a change  
**changes** - list of modules performing configuration changes - modules are executed in a specified order  
**module** - an object representing type of change i.e. run command, XML edit, jboss-cli operation  
**operation** - a step in a module like: adding XML attribute, removing element, ...  
