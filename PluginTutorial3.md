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

*file: `src/java/fi/muikku/plugins/fish/model/FishMessage.java`*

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

*file: `src/java/fi/muikku/plugins/fish/dao/FishMessageDAO.java`* 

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

*file: `src/java/fi/muikku/plugins/fish/DatabaseFishPluginDescriptor.java`*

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

*file: `src/java/fi/muikku/plugins/fish/DatabaseFishController.java`*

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

*file: `src/java/fi/muikku/plugins/fish/DatabaseFishBackingBean.java`*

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

---

