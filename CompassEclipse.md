[Back to home](Home)

## Compass setup

All the stylesheets in Muikku are written in SASS, a CSS pre-processing
language. To have a working installation, you need to compile the SASS
files as a part of your build. We use Compass for compilation,
but you can use any tool you like.

### Add a new builder

Add a new builder in your project properties (in project context menu):

![Builder](SassConfig1.png)

### Configure builder

Input the following information:

* *name*: A name unique in the whole workspace
* *location*: The location of your `compass` executable.
* *working directory*: `src/main/webapp/resources` under Muikku (absolute path)
* *arguments*: `compile --boring --trace`
* *refresh*: Specific resources under `src/main/webapp/resources/css`
* *run the builder*: At all occasions - specify resources as `src/main/webapp/resources/sass`

Do not tick *run in background*.

---

![Main](SassConfig2.png)

*Main config*

![Refresh](SassConfig3.png)

*Refresh config*

![Refresh Resources](SassConfig4.png)

*Refresh specified resources*

![Build](SassConfig5.png)

*Build config*

![Build Resources](SassConfig6.png)

*Build specified resources*