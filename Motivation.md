Configuration management in a containers world is typically composed from two parts.
* build time (aka docker build)
 * tweaks deployed component configuration to be reasonable for container
* execution time (aka docker run)
 * tweaks a container to fit the infrastructure - inject data sources for eap, set password for users, etc...

existing CM tools ansible, chef, saltstack, augeas are good for build time but are hard to use in execution time. Also typically they need a lot of dependencies and make container bigger. 

We want to use this tool to help us manage docker builds and also to server as PID 1 for container instead of shell scripts(will set up stuff and then execve() application - so application will stay still PID 1 in docker too)

The PoC should cover:
* xml file handlings
* shell script execution
* custom jboss modules(adding manager user, configuring HA, …)
