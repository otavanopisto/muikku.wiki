Plugin tutorial for Muikku
==========================

This is a step-by step tutorial that describes writing a simple
plugin for Muikku. The plugin used as an example is a simple fish
with some deep insights on life.

Plugin organization
-------------------

In Muikku, plugins are bundled in plugin libraries. Each library is
packaged as a `.jar` file. Other than that, plugins are independent;
any plugin can introduce any number of JPA Entities, DAOs,
controllers, views and REST services. The views can be widgets as well
as pages, and co-exist with other views in a single page.

Controller
----------

Our controller does very little: it only exposes a single method
that returns a random string from a collection of strings.

    package fi.muikku.plugins.fish;
    
    import javax.ejb.Stateful;
    import javax.enterprise.inject.Model;
    
Muikku is CDI-based, so you don't need to worry too much about dependencies.
    
    @Model
    @Stateful
    public class FishWidgetController {
    
All controllers you plan to access from your views need to be `@Named`.
`@Model` implements `@Named`, so `FishWidgetController` is accessible.
      
      public String getText(Long widgetId) {
        int index = Double.valueOf(Math.round(Math.random() * (texts.length - 1))).intValue();
        return texts[index];
      }
      
      private String[] texts = {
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

 The rest of the controller is standard Java.