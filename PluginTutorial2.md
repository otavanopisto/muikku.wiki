[Back to home](Home)

[Part 1](PluginTutorial)

[Part 3](PluginTutorial3)

## Plugin tutorial for Muikku, part 2: stateful widget, localized widget

This is a step-by step tutorial that describes writing a simple
plugin for Muikku. The plugin used as an example is a simple fish
with some deep insights on life.

The code in this tutorial is located in `example-plugin-2` project.

This time, we'll make two plugins based on the plugin made in part 1:

 - A stateful fish that never repeats a quote two times in a row
 - A localized fish that has different quotes for English and Finnish
 
### Step 1: Stateful fish refactoring
 
Let's start with a little renaming. Rename the classes and source files:

    FishPluginDescriptor -> StatefulFishPluginDescriptor
    FishWidgetBackingBean -> StatefulFishWidgetBackingBean
    FishWidgetController -> StatefulFishWidgetController

Use the Eclipse refactoring tool to also update the class references:

 ![Refactor Rename](RefactorRename.png)
 
We also need to update the file references and names:

*file: `src/main/resources/META-INF/resources/widgets/statefulfish.xhtml`*

    <?xml version="1.0" encoding="UTF-8"?>
    <ui:composition xmlns="http://www.w3.org/1999/xhtml"
        xmlns:ui="http://java.sun.com/jsf/facelets"
        xmlns:f="http://java.sun.com/jsf/core"
        xmlns:h="http://java.sun.com/jsf/html">
        
        <h:outputStylesheet name="css/fish.css"/>
        
        <div class="widget fishWidget">
          <span class="fishImage"></span>
          <span class="fishNotch"></span><span class="fishText">
            #{statefulFishWidgetBackingBean.text}
          </span>
        </div>
    </ui:composition>


*file: `src/main/java/fi/muikku/plugins/fish/StatefulFishPluginDescriptor.java`*

    ...
    @ApplicationScoped
    @Stateful
    public class StatefulFishPluginDescriptor implements PluginDescriptor {
    
      private static final String FISH_WIDGET_LOCATION = "environment.header.left";
      private static final String FISH_WIDGET_NAME = "statefulfish";
    
      @Inject
      private WidgetController widgetController;
    
      @Override
      public String getName() {
        return "statefulfish";
      }
    ...
 
### Step 2: Stateful fish functionality
 
The only functionality changes need to be made to the backing bean.

 *file: `src/main/java/fi/muikku/plugins/fish/StatefulFishWidgetBackingBean.java`*
 
    package fi.muikku.plugins.fish;
    
    import javax.enterprise.context.SessionScoped;
    
This used to be RequestScoped.
    
    import javax.inject.Inject;
    import javax.inject.Named;
    import java.util.Random;
    
    @Named
    
No changes.
    
    @SessionScoped
    
This introduces state to the bean: it can contain instance variables
that are persisted between requests. Session scope means that the
only one instance exists for each session: the instance is created
on first page load, and destroyed when the user closes the browser.

When a bean's scope is wider than `@RequestScoped`, it is serialized
between uses, so it must be `Serializable`. If a class is `Serializable`,
its instance variables must be `Serializable`, too. We need to add
`implements Serializable` also to the class definition of
`StatefulFishWidgetController`.
    
    public class StatefulFishWidgetBackingBean implements Serializable {
      @Inject
      private StatefulFishWidgetController fishWidgetController;
      
      public String getText() {
        int index;
        do {
          index = new Random().nextInt(fishWidgetController.getCount());
        } while (index == oldIndex);
        
The bean remembers the index of the last aphorism, so that no aphorism
is displayed two times in a row.
        
        oldIndex = index;
        return fishWidgetController.getText(index);
      }
      
      private int oldIndex = -1;
      
 Muikku code uses a convention where instance variables are defined in
 the end of the class. You can of course use any convention you like.
      
    }
    
### Step 3: Localized fish refactoring

Copy the old fish widget made in tutorial 1, and rename the classes
as in step 1.

    FishPluginDescriptor -> LocalizedFishPluginDescriptor
    FishWidgetBackingBean -> LocalizedFishWidgetBackingBean
    FishWidgetController -> LocalizedFishWidgetController

We also need to update the file references and names:

*file: `src/main/java/fi/muikku/plugins/fish/LocalizedFishPluginDescriptor.java`*

    ...
    @ApplicationScoped
    @Stateful
    public class StatefulFishPluginDescriptor implements PluginDescriptor {
    
      private static final String FISH_WIDGET_LOCATION = WidgetLocations.ENVIRONMENT_HEADER_LEFT;
      private static final String FISH_WIDGET_NAME = "localizedfish";
    
      @Inject
      private WidgetController widgetController;
    
      @Override
      public String getName() {
        return "statefulfish";
      }
    ...
 

### Step 4: Localization

Muikku is localized, so users can change the language they want to use.
Localizing plugins is recommended but not required.

Let's start by replacing the aphorisms with easily localizable
identifiers. The identifiers must be unique across the whole system.
    
*file: `src/main/java/fi/muikku/plugins/fish/LocalizedFishWidgetController.java`*

      ...
       private static final String[] texts = {
         "plugin.fish.message_01",
         "plugin.fish.message_02",
         "plugin.fish.message_03",
         "plugin.fish.message_04",
         "plugin.fish.message_05",
         "plugin.fish.message_06",
         "plugin.fish.message_07",
         "plugin.fish.message_08",
         "plugin.fish.message_09",
         "plugin.fish.message_10",
         "plugin.fish.message_11",
         "plugin.fish.message_12",
         "plugin.fish.message_13",
         "plugin.fish.message_14",
         "plugin.fish.message_15",
         "plugin.fish.message_16",
         "plugin.fish.message_17",
         "plugin.fish.message_18",
       };
     ...
     
Now, we need to make property files that map the identifiers to
aphorisms. Make one property file for each locale:

*file: `src/main/java/fi/muikku/plugins/fish/LocalizedFishPluginMessages_en.properties`*

    plugin.fish.message_01 = Ship it.
    plugin.fish.message_02 = Tagline, you're it!
    plugin.fish.message_03 = With your bare hands?!?
    plugin.fish.message_04 = Friction is a drag.
    plugin.fish.message_05 = Madness takes its toll.
    plugin.fish.message_06 = All's well that ends.
    plugin.fish.message_07 = I feel ... JUGULAR ...
    plugin.fish.message_08 = Try again.
    plugin.fish.message_09 = Did I SELL OUT yet??
    plugin.fish.message_10 = No guts, no glory.
    plugin.fish.message_11 = Save the bales!
    plugin.fish.message_12 = Better dead than mellow.
    plugin.fish.message_13 = 42
    plugin.fish.message_14 = Ignore previous fortune.
    plugin.fish.message_15 = Generic Fortune.
    plugin.fish.message_16 = This fortune is false.
    plugin.fish.message_17 = Dyslexics have more fnu.
    plugin.fish.message_18 = I represent a sardine!! 

### Step 5: Activating localization

One more step to make the localized messages show up:

*file: `src/main/resources/META-INF/resources/widgets/localizedfish.xhtml`*

    <?xml version="1.0" encoding="UTF-8"?>
    <ui:composition xmlns="http://www.w3.org/1999/xhtml"
        xmlns:ui="http://java.sun.com/jsf/facelets"
        xmlns:f="http://java.sun.com/jsf/core"
        xmlns:h="http://java.sun.com/jsf/html">
        
        <h:outputStylesheet name="css/fish.css"/>
        
        <div class="widget fishWidget">
          <span class="fishImageLocalized"></span>
          <span class="fishNotch"></span><span class="fishText">
      
No changes.
      
        #{i18n.text[localizedFishWidgetBackingBean.text]}
        
The i18n.text property contains the localized messages.
            
          </span>
        </div>
    </ui:composition>