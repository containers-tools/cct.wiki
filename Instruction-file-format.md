this is a very WIP - current formats servers POC purposes and it will definitively change. Any suggestion/bugs are welcomed!

the basic concept should look like:
``` yaml
- name: foo
  description: foo bar baz
  environment:
    - global_var: value
  changes:
    - module:
      - environment:
          - module_var: value
      - operation: operation args
```
where:  
* **name** - uniquely identifies a module - name-spacing is strongly recommend  
* **description** - user friendly description of a change - optional
* **changes** - list of modules performing configuration changes - modules are executed in a specified order  
* **module** - an object representing type of change i.e. run command, XML edit, jboss-cli operation  
* **operation** - a step in a module like: adding XML attribute, removing element, ...  
* **environment** - a list of variables - can be global for a change or local for any module

### Environment scope:
All variables are local to the object which defined them. and are overridden from top to bottom. So if there is same variable in module scope that value is used in module.

### Automatic environment usage in module arguments
If there is a situation where you a module has argument foo and a variable foo exists in that scope it is automatically used if there is no foo argument specified for that module so following YAML:

``` yaml
- name: jboss/os/logging
  description: configures JBOSS logging to JSON  subject:
  environment:
    - file: "/path/to/file.xml"
  changes:
    - xml:
      - delete: xpath=// 
      - delete: xpath=//
```
is equal to:
``` yaml
- name: jboss/os/logging
  description: configures JBOSS logging to JSON  subject:
  changes:
    - xml:
      - delete: xpath=// file="/path/to/file.xml"
      - delete: xpath=// file="/path/to/file.xml"
```