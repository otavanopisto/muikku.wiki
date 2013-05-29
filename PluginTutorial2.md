[Back to home](wiki/Home)
[Part 1](wiki/PluginTutorial)

## Plugin tutorial for Muikku, part 2: stateful widget, database-driven widget

This is a step-by step tutorial that describes writing a simple
plugin for Muikku. The plugin used as an example is a simple fish
with some deep insights on life.

The code in this tutorial is located in `example-plugin-2` project.

This time, we'll make two plugins based on the plugin made in part 1:

 - A stateful fish that never repeats a quote two times in a row
 - A database-driven fish that has configurable quotes
 
### Step 1: Stateful fish
 
Let's start with a little renaming. Rename the classes and source files:

    FishPluginDescriptor -> StatefulFishPluginDescriptor
    FishWidgetBackingBean -> StatefulFishWidgetBackingBean
    FishWidgetController -> StatefulFishWidgetController

Use the Eclipse refactoring tool to also update the class references:

 ![Refactor Rename](RefactorRename.png)
 
The only changes need to be made to the backing bean.

 *file: `StatefulFishWidgetBackingBean.java`*
 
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
    
    public class StatefulFishWidgetBackingBean {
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
    
 
 