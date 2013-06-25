[Back to home](Home)

## Plugin installation

Plugins are managed by Maven, so no file copying is required.
You need only two property files:

 * One for repositories containing the plugins
 * One for the plugin libraries you want to use
 
The syntax for **repository** properties:
 
     <name> = <URL>
     
The syntax for **plugin library** properties:
 
     <group id>.<artifact id> = <version>
     
The files are located through JBoss' `standalone.xml`. Add the following
system properties:

    <system-properties>
      <property name="muikku-plugin-libraries" value="/path/to/plugin/libraries/file"/>
      <property name="muikku-plugin-repositories" value="/path/to/plugin/repositories/file"/>
    </system-properties>
    
## Example configuration

*file: `jboss/standalone/configuration/standalone.xml`*

    <system-properties>
        <property name="PyramusWSAllowedIPs" value="127.0.0.1"/>
        <property name="muikku-plugin-libraries" value="../standalone/configuration/muikku-plugin-libraries.properties"/>
        <property name="muikku-plugin-repositories" value="../standalone/configuration/muikku-plugin-repositories.properties"/>
    </system-properties>
    
*file: `jboss/standalone/configuration/muikku-plugin-repositories.properties`*

    otavanopisto-snapshots=http://maven.otavanopisto.fi:7070/nexus/content/repositories/snapshots
    otavanopisto-releases=http://maven.otavanopisto.fi:7070/nexus/content/repositories/releases

*file: `jboss/standalone/configuration/muikku-plugin-libraries.properties`*

    fi.muikku.core-plugins=1.0.0-SNAPSHOT
    fi.muikku.example-plugin-2=1.0.0-SNAPSHOT