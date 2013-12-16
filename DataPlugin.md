[Back to home](Home)

## Data Plugin

Muikku data plugin is a core plugin that can be used to execute database scripts (e.g. SQL scripts) in application startup phase. 

## Configuration

Plugin can be configured via xml file. Configuration file is specified by adding system property "muikku-data" into standalone.xml.

For example if plugin data is configured in muikku-data.xml -file inside the JBoss standalone configuration folder, following line inside "system-properties" -tag into standalone.xml: 

    <property name="muikku-data" value="../standalone/configuration/muikku-data.xml"/>

Configuration file uses following syntax:

    <?xml version='1.0' encoding='UTF-8'?>
    <data>
      <script
        run="[ONCE,ALWAYS]"
        handler="HANDLER_NAME"
        url="url://to/script.file">
        <parameter name="parameter-name">parameter value</parameter>
      </script>
    </data>  
    
…where each script tag defines one script to be run. Script node requires run, handler and url elements and can contain 0…n parameter nodes.

  * **run** tag is used to control when script is run.
    * ONCE: script is run only once and ignored after that
    * ALWAYS: script is run everytime the application is started
  * **handler** defines a DataPluginScriptHandler that is used to exeute the script. Core plugins -plugin library contains only MySQL script handler but other plugins can register more handlers
  * **url** is the url into the script file.
  * **parameter** are optional elements that is used configure script execution. Default handler does not support any parameters.
  
**Example configuration file.** 

*Note that last script requires hsqldb-plugin to be loaded in order to work*

	<?xml version='1.0' encoding='UTF-8'?>
	<data xmlns="https://raw.github.com/otavanopisto/muikku/master/muikku-core-plugins/schema/1.0/muikku-data.xsd">
	  <script
	    run="ONCE"
	    handler="MySQL"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/test/001_user_groups_mysql.sql" />
	  <script
	    run="ONCE"
	    handler="MySQL"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/test/002_user_roles_mysql.sql" />
	  <script
	    run="ONCE"
	    handler="MySQL"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/test/003_workspace_types_mysql.sql" />
	  <script
	    run="ONCE"
	    handler="MySQL"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/test/004_workspace_settings.sql" />
	  <script
	    run="ONCE"
	    handler="MySQL"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/school-data-local/001_create_users_mysql.sql" />
	  <script
	    run="ALWAYS"
	    handler="HSQLDB"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/school-data-mock/001_mock_roles_hsqldb.sql">
	    <parameter name="database">school-data-mock</parameter>
	  </script>
	  <script
	    run="ALWAYS"
	    handler="HSQLDB"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/school-data-mock/002_mock_users_hsqldb.sql">
	    <parameter name="database">school-data-mock</parameter>
	  </script>
	  <script
	    run="ALWAYS"
	    handler="HSQLDB"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/school-data-mock/003_mock_subjects_courseidentifiers_hsqldb.sql">
	    <parameter name="database">school-data-mock</parameter>
	  </script>
	  <script
	    run="ALWAYS"
	    handler="HSQLDB"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/school-data-mock/004_mock_workspaces_hsqldb.sql">
	    <parameter name="database">school-data-mock</parameter>
	  </script>
	  <script
	    run="ALWAYS"
	    handler="HSQLDB"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/school-data-mock/005_mock_workspace_users_hsqldb.sql">
	    <parameter name="database">school-data-mock</parameter>
	  </script>
	  <script
	    run="ALWAYS"
	    handler="HSQLDB"
	    url="https://raw.github.com/otavanopisto/muikku/master/muikku-data/school-data-mock/006_mock_gradingscales_hsqldb.sql">
	    <parameter name="database">school-data-mock</parameter>
	  </script>
	</data>


## Handlers

Additional handlers can be registered by implementing `fi.muikku.plugins.data` interface. Implementation should be annonated as @Depended and @Stateful so the platform can discover them.   

    @Dependent
    @Stateful
    public class MyAwesomeDataPluginScriptHandler implements DataPluginScriptHandler {

Interface contains two methods: getName and executeScript. 

getName method is used to identify handlers so it should return an unique identifier for the strategy. 

    @Override
	public String getName() {
		return "AWESOME";
	}

executeScript method is the method that is used to execute the script. Method receives a url and map of parameters. 

    @Override
	public void executeScript(String uri, Map<String, String> parameters) {
	  if ("even-more-awesome".equals(parameters.get("mode"))) {
	    executeScriptInUnbelievableAwesomeWay(url);
	  } else {
	    executeScriptAwesomely(url);
	  }
    }

Finally script handler needs to be registered as a CDI bean. This can be done by adding handler class into the 	PluginDescriptor's getBeans list.

    @Override
	public List<Class<?>> getBeans() {
		return new ArrayList<Class<?>>(Arrays.asList(
			/* Data Plugin Scripts Handlers */
			MyAwesomeDataPluginScriptHandler.class
		));
	} 
