[Back to home](Home)

[Part 2](PluginTutorial2)

[Part 3](PluginTutorial3)

## Plugin tutorial for Muikku, part 1: stateless widget

This is a step-by step tutorial that describes writing a simple
plugin for Muikku. The plugin used as an example is a simple fish
with some deep insights on life.

The code in this tutorial is located in `example-plugin-1` project.

### Step 0: Setting up a plugin library project

Create a new Maven project:

![New Maven project](NewMavenProject.png)

Configure the `pom.xml` file as you like. Remember to add `plugin` as
a dependency:

![Maven dependencies](MavenDependencies.png)

### Step 1: Controller

Let's start with the heart of the plugin: the controller.  The
controller hosts a list of aphorisms and provides access to them.
Controllers are stateless services, the state is held elsewhere.

*file: `src/main/java/fi/muikku/plugins/fish/FishWidgetController.java`*

    package fi.muikku.plugins.fish;

    import javax.ejb.Stateless;
    import javax.enterprise.context.Dependent;

    @Stateless
    @Dependent
    public class FishWidgetController {

`@Dependent` means that the controller object exists only to serve one
client, and has the same lifetime as the client - the client owns the
controller.

`@Stateless` means that the controller has no state of its own. No
changes you make to instance variables are permanent.

      public String getText(int index) {
        return texts[index];
      }
      
      public int getCount() {
        return texts.length;
      }

Simple methods to access the aphorisms.

      private static final String[] texts = {
        "Pilkkiin en tartu enää!",
        "Vastarannan kiiski?",
        "Kuin kala verkossa",
        "Vastustan verkkokalastusta",
        "Sano muikku!",
        "Hyppää sekaan soppaan",
        "Simmut kiinni kun sukellat",
        "Tieto ei kellu, se pitää sukeltaa",
        "Älä anna virran viedä",
        "Kuka pelkää paholaisrauskua",
        "Onpa komia kampela",
        "Älä elä suomut silmillä",
        "Kato, kalapuikko!",
        "Liikaa happea, taju lähtee",
        "Jansson kiusaa mua",
        "Hauki on kala",
        "Syökää kanaa, syökää kanaa!",
        "Ajattelen, siis olen!",
      };
    }

The list of the aphorisms. Read-only!

### Step 2: Backing Bean

Backing bean is the "code-behind" for the widget. It contains the
widget state (if necessary) and exposes the widget's properties to the
views. Our widget is stateless: it produces a random aphorism every
time. The only thing the bean has to do is expose a `text` property
which contains the random aphorism.

*file: `src/main/java/fi/muikku/plugins/fish/FishWidgetBackingBean.java`*

    package fi.muikku.plugins.fish;

    import javax.enterprise.context.RequestScoped;
    import javax.inject.Inject;
    import javax.inject.Named;
    import java.util.Random;

    @Named
    @RequestScoped
    public class FishWidgetBackingBean {

The backing bean is `@Named`. That means that it can be accessed from
views by its class name. `@RequestScoped` controls the bean's
lifetime: a new bean is created on every HTTP request.

      @Inject
      private FishWidgetController fishWidgetController;

The controller we wrote in step 1 is automatically created and
assigned to the fishWidgetController variable.

      public String getText() {
        int index = new Random().nextInt(fishWidgetController.getCount());
        return fishWidgetController.getText(index);
      }
    }

This is an aphorism dispenser: it gets a random aphorism from the
controller and passes it on. Note that it is a property getter, so
views can access it with `fishWidgetBackingBean.text`.

### Step 3: View

The view is implemented as a JSF facelet composition, stored in a
XHTML file. The file is saved under `META-INF/resources/widgets`.
The contents of the composition are inserted into the page, in the
appropriate location.

*file: `src/resources/META-INF/resources/widgets/fish.xhtml`*

    <?xml version="1.0" encoding="UTF-8"?>
    <ui:composition xmlns="http://www.w3.org/1999/xhtml"
        xmlns:ui="http://java.sun.com/jsf/facelets"
        xmlns:f="http://java.sun.com/jsf/core"
        xmlns:h="http://java.sun.com/jsf/html">

The first line declares the file as XML, and the rest
define the root element and the XML namespaces used
by the view.

        <h:outputStylesheet name="css/fish.css"/>

This line includes our CSS stylesheet in the resulting page's header

        <div class="widget fishWidget">
          <span class="fishImage"></span>
          <span class="fishNotch"></span><span class="fishText">

Familiar HTML div elements.

        #{fishWidgetBackingBean.text}

This is a piece of EL (Expression Language). It retrieves the `text`
property of the bean `@Named` `fishWidgetBackingBean`.
    
          </span>
        </div>
    </ui:composition>

Now, the styles:

*file: `fish.css`*

    @CHARSET "UTF-8";
    
    .fishWidget {
        text-align: left;
    }
    
    .fishImage {
        display: inline-block;
        width: 44px;
        height: 32px;
        background-image: url(#{resource['gfx/fish.png']});
        
Use EL here to retrieve the correct URL for the fish image, regardless
of the plugin implementation.
        
        vertical-align: bottom;
    }
    
    .fishText {
        color: black;
        vertical-align: bottom;
        background-color: white;
        border-radius: 5px;
        padding: 5px;
        margin-left: -1px;
        z-index: 1000;
    }
    
    .fishNotch {
        display: inline-block;
        width: 0; 
        height: 0; 
        border-top: 8px solid transparent;
        border-bottom: 8px solid transparent; 
        border-right: 8px solid white;
        margin-right: -1px; 
        z-index: -1000;
    }

### Step 4: Plugin descriptor

The plugin itself is now complete, but it still needs to be glued to
the Muikku core. The gluing is done with a plugin descriptor. The
descriptor lists the classes used by the plugin, and performs
initialization.

*file: `src/main/java/fi/muikku/plugins/fish/FishPluginDescriptor.java`*

    package fi.muikku.plugins.fish;

    import java.util.ArrayList;
    import java.util.Arrays;
    import java.util.List;

    import javax.ejb.Stateful;
    import javax.enterprise.context.ApplicationScoped;
    import javax.inject.Inject;

    import fi.muikku.WidgetLocations;
    import fi.muikku.controller.WidgetController;
    import fi.muikku.model.widgets.DefaultWidget;
    import fi.muikku.model.widgets.Widget;
    import fi.muikku.model.widgets.WidgetLocation;
    import fi.muikku.model.widgets.WidgetVisibility;
    import fi.muikku.plugin.PluginDescriptor;

    @ApplicationScoped
    @Stateful
    public class FishPluginDescriptor implements PluginDescriptor {

The plugin is created when the application starts, so it is
`@ApplicationScoped`. It also has instance variables that could be
modified, so it is `@Stateful`.

      private static final String FISH_WIDGET_LOCATION = WidgetLocations.ENVIRONMENT_HEADER_LEFT;
      private static final String FISH_WIDGET_NAME = "fish";
      private static final int FISH_WIDGET_SIZE = 8;

The `FISH_WIDGET_LOCATION` defines the spot in the UI where the widget
is to be placed. `WidgetLocations.ENVIRONMENT_HEADER` is a pre-defined
constant for the page header. `FISH_WIDGET_NAME` is important: it is
used to find the XHTML file that defines the widget UI.

      @Inject
      private WidgetController widgetController;

The controller object we use to register the widget.

      @Override
      public String getName() {
        return "fish";
      }

The plugin's (as opposed to widget's) name. A single plugin can
contain multiple widgets, among other things.

      @Override
      public void init() {
        Widget widget = widgetController.findWidget(FISH_WIDGET_NAME);
        if (widget == null) {
          widget = widgetController.createWidget(FISH_WIDGET_NAME, FISH_WIDGET_SIZE, WidgetVisibility.EVERYONE);
        }

A `Widget` object defines blueprints for the widget: you can use it in
multiple places to get multiple widgets. Use the `visibility`
parameter to control who can see the widget. In this case, our fishie
has nothing to hide, so we'll use `WidgetVisibility.EVERYONE`.

        WidgetLocation widgetLocation = widgetController.findWidgetLocation(FISH_WIDGET_LOCATION);
        if (widgetLocation == null) { // TODO: In a perfect world, there would be no null checks
          widgetLocation = widgetController.createWidgetLocation(FISH_WIDGET_LOCATION);
        }

The location object is set up here.

        DefaultWidget defaultWidget = widgetController.findDefaultWidget(widget, widgetLocation);
        if (defaultWidget == null) {
          defaultWidget = widgetController.createDefaultWidget(widget, widgetLocation);
        }
      }

These lines actually place the widget on the page. The `DefaultWidget`
object represents a widget, placed into a certain *widget space*,
that's visible in the UI by default. An `UserWidget` would be visible
only if the user wishes so.

      @Override
      public List<Class<?>> getBeans() {
        return new ArrayList<Class<?>>(Arrays.asList(
        /* Controllers */

        FishWidgetController.class,

        /* Backing Beans */

        FishWidgetBackingBean.class));
      }
    }

The classes used by the plugin need to be exposed to Muikku core. The
`getBeans` method lists the beans that are used by the plugin.

### Step 5: Plugin library descriptor

Now the plugin is ready, but plugins are deployed in libraries, not
individually. To finish your plugin library, create a plugin library
descriptor:

*file: `src/main/java/fi/muikku/plugins/FishPluginLibraryDescriptor.java`*

    package fi.muikku.plugins;

    import java.util.ArrayList;
    import java.util.Arrays;
    import java.util.List;

    import fi.muikku.plugin.PluginDescriptor;
    import fi.muikku.plugin.PluginLibraryDescriptor;
    import fi.muikku.plugins.fish.FishPluginDescriptor;

    public class FishPluginLibraryDescriptor implements PluginLibraryDescriptor {
        @Override
        public String getName() {
            return "fish-plugins";
        }
        
        @Override
        public List<Class<? extends PluginDescriptor>> getPlugins() {
            return new ArrayList<Class<? extends PluginDescriptor>>(Arrays.asList(
              FishPluginDescriptor.class,
            ));
        }
    }