Plugin tutorial for Muikku, part 1: stateless widget
====================================================

This is a step-by step tutorial that describes writing a simple
plugin for Muikku. The plugin used as an example is a simple fish
with some deep insights on life.

Step 1: Controller
------------------

Let's start with the heart of the plugin: the controller.  The
controller hosts a list of aphorisms and provides access to them.
Controllers are stateless services, the state is held elsewhere.

*file: `FishWidgetController.java`*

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
        "Parsa!"
      };
    }

The list of the aphorisms. Read-only!

Step 2: Backing Bean
--------------------

Backing bean is the "code-behind" for the widget. It contains the
widget state (if necessary) and exposes the widget's properties to the
views. Our widget is stateless: it produces a random aphorism every
time. The only thing the bean has to do is expose a `text` property
which contains the random aphorism.

*file: `FishWidgetBackingBean.java`*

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
