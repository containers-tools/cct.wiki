this page is a very very wip - depends extremely on [Instruction file format](Instruction file format)

### create jboss admin user
``` yaml
config_item:
   description: add administrator user
   changes:
     - jboss-cli:
         - add-user: username=$EAP_ADMIN_USERNAME password=topsecret admin=true
```

### create jboss regular user
``` yaml
config_item:
   description: add regular user
   changes:
    - jboss:
      - add-user: username=$EAP_ADMIN_USERNAME password=topsecret admin=true
    - jboss-eap-6-os:
      - add-admin-user:
```

#### configura ha
``` yaml
config_item:
   description: configure HA
   changes:
   - jboss-openshift:
      - configure_ha:
```

### create a datasource based on env variables
``` yaml
config_item:
   description: setup datasource
   environment:
     - file : standalone.xml
   changes:
     - jboss:
         - create_datasource: 
```

### run some xml stuff and exc some shell
``` yaml
config_item:
  description: configures JBOSS logging to JSON  subject:
  environment:
    - file: “/path/to/file.xml”
  changes:
    - xml:
      - delete: xpath=// 
      - delete: xpath=//
    - shell:
      - run: ln -s #subject# /path/to/fileaaaaa.xml
      - run: /custom/bash/script.sh
    - xml:
      - delete: xpath=//
      - delete: xpath=//
```