this page is a very very wip - depends extremely on [Instruction file format](Instruction file format)

### create jboss admin user
``` yaml
-  name: jboss/user/add_admin
   description: add administrator user
   changes:
     - jboss-cli:
         - add-user: username=$EAP_ADMIN_USERNAME password=topsecret admin=true
```

### create jboss regular user
``` yaml
-  name: jboss/user/add_regular
   description: add regular user
   changes:
    - jboss:
      - add-user: username=$EAP_ADMIN_USERNAME password=topsecret admin=true
    - jboss-eap-6-os:
      - add-admin-user:
```

#### configura ha
``` yaml
-  name: jboss/os/eap/cluster
   description: configure HA
   changes:
   - jboss-openshift:
      - configure_ha:
```

### create a datasource based on env variables
``` yaml
-  name: os/jboss/setup_datasource
   description: setup datasource
   environment:
     - file : standalone.xml
   changes:
     - jboss:
         - create_datasource: 
```

### run some xml stuff and exc some shell
``` yaml
- name: os/jboss/logging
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