[Back to home](Home)

[Part 1](PluginTutorial)

[Part 2](PluginTutorial)

## Plugin tutorial for Muikku, part 3: database-driven widget

This is a step-by step tutorial that describes writing a simple
plugin for Muikku. The plugin used as an example is a simple fish
with some deep insights on life.

The code in this tutorial is located in `example-plugin-3` project.

This time, we'll make a plugin based on the plugin made in part 1:

 - A database-driven fish that has configurable quotes
 
### Step 1: Database fish refactoring
 
Rename the classes and source files:

    FishPluginDescriptor  -> DatabaseFishPluginDescriptor
    FishWidgetBackingBean -> DatabaseFishWidgetBackingBean
    FishWidgetController  -> DatabaseFishWidgetController

Use the Eclipse refactoring tool to also update the class references:

 ![Refactor Rename](RefactorRename.png)
 
We also need to update the file references and names:

*file: `databasefish.xhtml`*

    <?xml version="1.0" encoding="UTF-8"?>
    <ui:composition xmlns="http://www.w3.org/1999/xhtml"
        xmlns:ui="http://java.sun.com/jsf/facelets"
        xmlns:f="http://java.sun.com/jsf/core"
        xmlns:h="http://java.sun.com/jsf/html">
        
        <h:outputStylesheet name="css/fish.css"/>
        
        <div class="widget fishWidget">
          <span class="fishImage"></span>
          <span class="fishNotch"></span><span class="fishText">
            #{databaseFishWidgetBackingBean.text}
          </span>
        </div>
    </ui:composition>


*file: `DatabaseFishPluginDescriptor.java`*

    ...
    @ApplicationScoped
    @Stateful
    public class StatefulFishPluginDescriptor implements PluginDescriptor {
    
      private static final String FISH_WIDGET_LOCATION = WidgetLocations.ENVIRONMENT_HEADER_LEFT;
      private static final String FISH_WIDGET_NAME = "databasefish";
    
      @Inject
      private WidgetController widgetController;
    
      @Override
      public String getName() {
        return "databasefish";
      }
    ...
 
### Step 2: Domain model

Our domain model has a single entity class: a fish message.

*file: `src/main/java/fi/muikku/plugins/fish/model/FishMessage.java`*

    package fi.muikku.plugins.fish.model;
    
    import javax.persistence.Column;
    import javax.persistence.Entity;
    import javax.persistence.GeneratedValue;
    import javax.persistence.GenerationType;
    import javax.persistence.Id;
    
    import javax.validation.constraints.NotNull;
    import org.hibernate.validator.constraints.NotEmpty;
    
    @Entity
    public class FishMessage {
    
`@Entity` marks the class as JPA entity that can be persisted.
    
      public Long getId() {
        return id;
      }
      
      public String getContent() {
        return content;
      }
    
      public void setContent(String content) {
        this.content = content;
      }
    
      @Id
      @GeneratedValue(strategy = GenerationType.IDENTITY)
      private Long id;
    
      @Column (nullable = false)
      @NotNull
      @NotEmpty
      private String content;
    }
    
The entity has only a single field (apart from ID), that contains the
message to be displayed. Don't worry about modifying the table schema,
it is handled automatically.

## Step 2: Data Access Object (DAO)

All data access is encapsulated into data access objects, that
use JPA to manipulate the database.

*file: `src/main/java/fi/muikku/plugins/fish/dao/FishMessageDAO.java`* 

    package fi.muikku.plugins.fish.dao;
    
    import fi.muikku.dao.DAO;
    import fi.muikku.plugin.PluginDAO;
    import fi.muikku.plugins.fish.model.FishMessage;
    
    @DAO
    public class FishMessageDAO extends PluginDAO<FishMessage> {
    
We inherit from `PluginDAO` class, that gives most of the functionality for free
(`listAll` for example).
    
      private static final long serialVersionUID = -19075691136L;
      
      public FishMessage create(String content) {
        FishMessage fishMessage = new FishMessage();
        fishMessage.setContent(content);
        getEntityManager().persist(fishMessage);
        return fishMessage;
      }
      
      public void delete(FishMessage fishMessage) {
        super.delete(fishMessage);
      }
    }
    
Creation and deletion are not present in the parent class, so we define them.

## Step 3: Register DAO and entity

*file: `src/main/java/fi/muikku/plugins/fish/DatabaseFishPluginDescriptor.java`*

    public class DatabaseFishPluginDescriptor implements PluginDescriptor,
                                                         PersistencePluginDescriptor {

Add a new interface (`PersistencePluginDescriptor`) to the plugin descriptor
         
      @Override
      public List<Class<?>> getBeans() {
        return new ArrayList<Class<?>>(Arrays.asList(
        /* DAOs */
        FishMessageDAO.class,
            
        /* Controllers */
    
        DatabaseFishWidgetController.class,
    
        /* Backing Beans */
    
        DatabaseFishWidgetBackingBean.class));
      }
      
We need to register the new beans as well as the old ones.

      @Override
      public Class<?>[] getEntities() {
        return new Class<?>[] {
          FishMessage.class,
        };
      }
      
Entities are registered separately.

## Step 4: Convert controller to use database

*file: `src/main/java/fi/muikku/plugins/fish/DatabaseFishWidgetController.java`*

      @Inject
      private FishMessageDAO fishMessageDAO;
      
      public String getText(int index) {
        try {
          return fishMessageDAO.listAll(index, 1).get(0).getContent();
        } catch (IndexOutOfBoundsException ex) {
          throw new IndexOutOfBoundsException("Fish message index out of bounds.");
        }
      }
      
We use the DAO to access the database.

Previously, we knew that there was at least one message to choose from.
Now, the `FishMessages` table can be empty, so handling code must be added to
`DatabaseFishBackingBean.getText`:

*file: `src/java/fi/muikku/plugins/fish/DatabaseFishWidgetBackingBean.java`*

      public String getText() {
        Long count = fishWidgetController.getCount();
        if (count == null || count == 0) {
          return localeController.getText("No messages.");
        } else if (count > Integer.MAX_VALUE) {
          return localeController.getText("Too many messages.");
        } else {
          int index = new Random().nextInt(count.intValue());
          return fishWidgetController.getText(index);
        }
      }

The fish now cites the aphorisms from the database, but you have to add
them manually, as there's no administration view.

## Step 5: Administration view

To administrate the fish messages, methods for listing, adding and removing need to be added:

*file: `src/main/java/fi/muikku/plugins/fish/DatabaseFishWidgetController.java`*

    public List<FishMessage> getAllMessages() {
      return Collections.unmodifiableList(fishMessageDAO.listAll());
    }
    
    public void addText(String text) {
      fishMessageDAO.create(text);
    }
    
    public void removeById(Long id) {
      fishMessageDAO.delete(fishMessageDAO.findById(id));
    }
    
They are hooked up to the view through backing bean:

*file: `src/main/java/fi/muikku/plugins/fish/DatabaseFishWidgetBackingBean.java`*

      public List<FishMessage> getAllMessages() {
        return fishWidgetController.getAllMessages();
      }
      
      public void removeById(Long id) {
        fishWidgetController.removeById(id);
      }
      
      public String getPendingMessage() {
        return pendingMessage;
      }
    
      public void setPendingMessage(String pendingMessage) {
        this.pendingMessage = pendingMessage;
      }
      
      public void submitPendingMessage() {
        fishWidgetController.addText(pendingMessage);
        pendingMessage = "";
      }
    
      private String pendingMessage = ""; 

The pending message is bound to a view form element.

*file: `src/main/resources/META-INF/resources/settings/fish.xhtml`*

    <?xml version="1.0" encoding="UTF-8"?>
    <ui:composition xmlns="http://www.w3.org/1999/xhtml"
        xmlns:ui="http://java.sun.com/jsf/facelets"
        xmlns:f="http://java.sun.com/jsf/core"
        xmlns:h="http://java.sun.com/jsf/html"
        template="/WEB-INF/templates/plugins.xhtml">

Note the `plugins.xhtml` template, it contains the navigation plugins.
    
      <ui:define name="content">
          
      <h:outputStylesheet name="css/fishsettings.css"/>
        <div class="grid_22">  
        <h:dataTable value="#{databaseFishWidgetBackingBean.allMessages}"
                     var="msg"
                     headerClass="grid_6"
                     columnClasses="grid_6,grid_6,grid_6">
                     
          <h:column>
            <f:facet name="header">#{i18n.text['plugin.fish.id']}</f:facet>
            #{msg.id}
          </h:column>
          <h:column>
            <f:facet name="header">#{i18n.text['plugin.fish.content']}</f:facet>
            #{msg.content}
          </h:column>
          <h:column>
            <f:facet name="header"></f:facet>
            <h:form>
              <h:commandButton action="#{databaseFishWidgetBackingBean.removeById(msg.id)}" value="#{i18n.text['plugin.fish.remove']}" />

The parameters in EL method calls are a JBoss EL extension.

            </h:form>
          </h:column>
        </h:dataTable>
        <hr class="fishSettingsSeparator" />
        <h:form>
          <h:inputText id="messageContent"
                       value="#{databaseFishWidgetBackingBean.pendingMessage}"
                       class="grid_6"/>
                       
The input field is bound to a property of the backing bean.

          <h:commandButton action="#{databaseFishWidgetBackingBean.submitPendingMessage}"
                           value="#{i18n.text['plugin.fish.submit']}"
                           class="grid_3"/>
        </h:form>
        </div>
      </ui:define>
    </ui:composition>
    
The last step is hooking the administration view to the settings editor, so users can find it.
We'll use a widget for that:

*file: `src/main/resources/META-INF/resources/widgets/fishadmin.xhtml`*

    <?xml version="1.0" encoding="UTF-8"?>
    <ui:composition xmlns="http://www.w3.org/1999/xhtml"
        xmlns:ui="http://java.sun.com/jsf/facelets"
        xmlns:f="http://java.sun.com/jsf/core"
        xmlns:h="http://java.sun.com/jsf/html">
        
        <h:outputStylesheet name="css/fish.css"/>
        
        <div class="widget">
          <h:link outcome="/settings/fish.xhtml" value="#{i18n.text['plugin.fish.admin']}"/>
        </div>
    </ui:composition>
    
The widget needs to be registered. We'll also activate localization, so the plugin is production-ready:
    
*file: `src/main/java/fi/muikku/plugins/fish/DatabaseFishPluginDescriptor.java`*
    
    package fi.muikku.plugins.fish;
    
    import java.util.ArrayList;
    import java.util.Arrays;
    import java.util.List;
    import java.util.ResourceBundle;
    
    import javax.ejb.Stateful;
    import javax.enterprise.context.ApplicationScoped;
    import javax.inject.Inject;
    
    import org.apache.commons.lang3.LocaleUtils;
    
    import fi.muikku.WidgetLocations;
    import fi.muikku.controller.WidgetController;
    import fi.muikku.i18n.LocaleBundle;
    import fi.muikku.i18n.LocaleLocation;
    import fi.muikku.model.widgets.DefaultWidget;
    import fi.muikku.model.widgets.Widget;
    import fi.muikku.model.widgets.WidgetLocation;
    import fi.muikku.model.widgets.WidgetVisibility;
    import fi.muikku.plugin.LocalizedPluginDescriptor;
    import fi.muikku.plugin.PersistencePluginDescriptor;
    import fi.muikku.plugin.PluginDescriptor;
    import fi.muikku.plugins.fish.dao.FishMessageDAO;
    import fi.muikku.plugins.fish.model.FishMessage;
    
    @ApplicationScoped
    @Stateful
    public class DatabaseFishPluginDescriptor implements PluginDescriptor,
                                                         PersistencePluginDescriptor,
                                                         LocalizedPluginDescriptor {
    
      private static final String FISH_WIDGET_LOCATION = WidgetLocations.ENVIRONMENT_HEADER_LEFT;
      private static final String FISH_WIDGET_NAME = "databasefish";
      private static final String FISH_ADMIN_WIDGET_LOCATION = WidgetLocations.PLUGIN_SETTINGS_CONTENT_SIDEBAR_LEFT;
      private static final String FISH_ADMIN_WIDGET_NAME = "fishadmin";
      private static final Integer FISH_WIDGET_MINIMUM_SIZE = 8; 
      private static final Integer FISH_ADMIN_MINIMUM_SIZE = 4; 
    
      @Inject
      private WidgetController widgetController;
    
      @Override
      public String getName() {
        return "databasefish";
      }
    
      @Override
      public void init() {
        Widget widget = widgetController.findWidget(FISH_WIDGET_NAME);
        if (widget == null) {
          widget = widgetController.createWidget(FISH_WIDGET_NAME, FISH_WIDGET_MINIMUM_SIZE, WidgetVisibility.EVERYONE);
        }
    
        WidgetLocation widgetLocation = widgetController.findWidgetLocation(FISH_WIDGET_LOCATION);
        if (widgetLocation == null) { // TODO: In a perfect world, there would be no null checks
          widgetLocation = widgetController.createWidgetLocation(FISH_WIDGET_LOCATION);
        }
    
        DefaultWidget defaultWidget = widgetController.findDefaultWidget(widget, widgetLocation);
        if (defaultWidget == null) {
          defaultWidget = widgetController.createDefaultWidget(widget, widgetLocation);
        }
        
        Widget adminWidget = widgetController.findWidget(FISH_ADMIN_WIDGET_NAME);
        if (adminWidget == null) {
          adminWidget = widgetController.createWidget(FISH_ADMIN_WIDGET_NAME,
                                                      FISH_ADMIN_MINIMUM_SIZE,
                                                      WidgetVisibility.AUTHENTICATED);
        }
    
        WidgetLocation adminWidgetLocation = widgetController.findWidgetLocation(FISH_ADMIN_WIDGET_LOCATION);
        if (adminWidgetLocation == null) { // TODO: In a perfect world, there would be no null checks
          adminWidgetLocation = widgetController.createWidgetLocation(FISH_ADMIN_WIDGET_LOCATION);
        }
    
        DefaultWidget adminDefaultWidget = widgetController.findDefaultWidget(adminWidget, adminWidgetLocation);
        if (adminDefaultWidget == null) {
          adminDefaultWidget = widgetController.createDefaultWidget(adminWidget, adminWidgetLocation);
        }
      }
    
      @Override
      public List<Class<?>> getBeans() {
        return new ArrayList<Class<?>>(Arrays.asList(
            
        /* DAOs */
            
        FishMessageDAO.class,
            
        /* Controllers */
    
        DatabaseFishWidgetController.class,
    
        /* Backing Beans */
    
        DatabaseFishWidgetBackingBean.class));
      }
    
      @Override
      public Class<?>[] getEntities() {
        return new Class<?>[] {
          FishMessage.class,
        };
      }
      
      @Override
      public List<LocaleBundle> getLocaleBundles() {
        List<LocaleBundle> bundles = new ArrayList<LocaleBundle>();
        bundles.add(new LocaleBundle(LocaleLocation.APPLICATION, ResourceBundle.getBundle("fi.muikku.plugins.fish.DatabaseFishPluginMessages", LocaleUtils.toLocale("fi"))));
        bundles.add(new LocaleBundle(LocaleLocation.APPLICATION, ResourceBundle.getBundle("fi.muikku.plugins.fish.DatabaseFishPluginMessages", LocaleUtils.toLocale("en"))));
        return bundles;
      }
    
    }
    
Locale bundle:

*file: `src/main/java/fi/muikku/plugins/fish/DatabaseFishPluginMessages_en.java`*

    plugin.fish.id = Id
    plugin.fish.content = Content
    plugin.fish.remove = Remove
    plugin.fish.submit = Submit new message
    plugin.fish.admin = Fish widget messages
    plugin.fish.noMessages = No messages.
    plugin.fish.tooManyMessages = Too many messages.

---

