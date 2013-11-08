# Setting up Muikku in Eclipse

### Importing Muikku to eclipse

First you need to clone muikku repository from github.
git clone git@github.com:otavanopisto/muikku.git

when using ssh link you need to generate ssh keys.
https://help.github.com/articles/generating-ssh-keys

Then you need to import the project to eclipse using File → Import → Maven → Existing maven projects. Select muikku folder and when projects are listed select everything except the root.

[[import.png]]

### Installing Mysql driver to JBOSS as 7

Then you need to install mysql driver to your jboss server to do this you need to download mysql driver http://www.mysql.com/downloads/connector/j/   and underneath $JBOSS_HOME/modules/com create a folder mysql and within mysql create a folder called main. Your directory structure should look like: $JBOSS_HOME/modules/com/mysql/main. 

Extract and copy the mysql-connector-java-5.1.21-bin.jar file to the newly created directory underneath main. You need to create module.xml file under the main directory aswell, contents of this file should be:

```xml
<?xmlversion="1.0"encoding="UTF-8"?>

<module xmlns="urn:jboss:module:1.0" name="com.mysql">
  <resources>
     <resource-root path="mysql-connector-java-5.1.21-bin.jar"/>              
  </resources>
  <dependencies>
     <module name="javax.api"/>
  </dependencies>
</module>
```

Contents of folder $JBOSS_HOME/modules/com/mysql/main should now be:
* module.xml
* mysql-connector-java-5.1.21-bin.jar

Mysql module is now installed to JBOSS then you need to add the datasource into standalone.xml. This is done by replacing the content of ```<datasources>``` block with:

```xml
 <datasource jta="true" jndi-name="java:/jdbc/muikku" pool-name="jdbc/muikku" enabled="true" use-ccm="false"> 
 	<connection-url>jdbc:mysql://localhost:3306/muikku</connection-url> 
 	<driver>mysql</driver> 
 	<security> 
 		<user-name>{your db username}</user-name> 
 		<password>{your db password}</password> 
 	</security> 
 	<validation> 
 		<check-valid-connection-sql>SELECT 1</check-valid-connection-sql> 
 		<validate-on-match>false</validate-on-match> 
 		<background-validation>false</background-validation> 
 	</validation> 
 	<statement> 
 		<share-prepared-statements>false</share-prepared-statements> 
 	</statement> 
 </datasource> 
 <datasource jta="false" jndi-name="java:/jdbc/muikku-h2" pool-name="muikku-h2" use-java-context="true" use-ccm="false"> 
 	<connection-url>jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE</connection-url> 
 	<driver-class>org.h2.Driver</driver-class> 
 	<driver>h2</driver> 
 	<pool> 
 		<min-pool-size>1</min-pool-size> 
 		<max-pool-size>200</max-pool-size> 
 	</pool> 
 	<validation> 
 		<check-valid-connection-sql>SELECT 1</check-valid-connection-sql> 
 		<validate-on-match>true</validate-on-match> 
 		<background-validation>false</background-validation> 
 	</validation> 
 	<statement> 
 		<share-prepared-statements>false</share-prepared-statements> 
 	</statement> 
</datasource>   
```

### Configuring standalone.xml for Muikku

Muikku needs some configuration. More information:  
* https://github.com/otavanopisto/muikku/wiki/DataPlugin
* https://github.com/otavanopisto/muikku/wiki/PluginInstallation

If you want just to get muikku up and running quickly in your eclipse environment add these properties to your standalone.xml

```xml
<property name="muikku-plugin-libraries" value="{PATH TO MUIKKU}/muikku-data/muikku-plugin-libraries.properties"/>
<property name="muikku-plugin-repositories" value="{PATH TO MUIKKU}/muikku-data/muikku-pluginrepositories.properties"/>
<property name="muikku-data" value="{PATH TO MUIKKU}/muikku-data/muikku-data.xml"/>
```

If you need to use deus-nex-documents then you also need this property, if you don't know what deus-nex-documents are you don't need this.

```xml
<property name="muikku-deus-nex-machina-password" value="{password}"/>
```

### Other Configuration

Make sure that you have Annotation Processing set to experimental in eclipse (Window → Preferences → Maven -->Annotation Processing) 
[[annotation_pros.png]]

You need to modify server VM arguments, to do this double click the server and select “Open launch configuration”
[[launch_conf.png]]

From there set VM arguments -Xmx2048m and -XX:MaxPermSize=1024m these allow JBOSS server to use bit more memory. You need also to add new argument: -Declipse.workspace={path to muikku}

### Using compass to build .css files

You need to include Compass (or other scss builder) in your project. If you want to use compass follow instructions here: [https://github.com/otavanopisto/muikku/wiki/CompassEclipse](https://github.com/otavanopisto/muikku/wiki/CompassEclipse)

Now you should have working instance of muikku. Next thing you could do is to [develop your own plugin!](https://github.com/otavanopisto/muikku/wiki/PluginTutorial)!
