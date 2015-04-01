**Hot Graphic** is a *content presentation component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
When a user clicks on a hot spot within the image, a popup is displayed that consists of text with an image.

When the viewport size changes to the smallest range (e.e.g, smart phone), this component behaves like Adapt's [**Narrative** component (adapt-contrib-narrative)](https://github.com/adaptlearning/adapt-contrib-narrative). All information remains available but is formatted as a narrative rather than triggered by hot spots.

![The hot graphic component in action.](https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/hotgraphic01.gif)

##Installation

**Hot Graphic** is bundled with the [Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring). Its installation is also a part of the typical [Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) installation. 

If **Hot Graphic** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt Command Line Interface](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-hotgraphic`

Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
`"adapt-contrib-hotgraphic": "*"`  
Then running the command:  
`adapt install`  
(This second method will reinstall all plugins listed in adapt.json.)
