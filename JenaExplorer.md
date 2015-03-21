# Introduction

The Jena Explorer View is a key component of the Jena perspective in that it provides a persistent list of connections to Jena stores. In the image below you can see the Jena Explorer in the bottom left of the perspective showing two connections.

![](https://raw.githubusercontent.com/johnstonskj/jenatool/master/org.johnstonshome.jenatool.help/html/images/jt-perspective.png)

## Actions 

The Jena Explorer View provides the following actions:

* ![](https://raw.githubusercontent.com/johnstonskj/jenatool/master/org.johnstonshome.jenatool.ui/icons/connection_new.gif) on Toolbar, any tree item: Adds a new connection by invoking the new connection wizard.
* ![](https://raw.githubusercontent.com/johnstonskj/jenatool/master/org.johnstonshome.jenatool.ui/icons/object_delete.gif) on Toolbar, any connection: Removes the selected connection from the view (does prompt before deletion).
* ![](https://raw.githubusercontent.com/johnstonskj/jenatool/master/org.johnstonshome.jenatool.ui/icons/connection_edit.gif) on Toolbar, any connection: Sets the currently selected connection as the default for "quick" actions.

All connections added to the view are persisted so that the list will be remembered across Eclipse sessions. However, the default connection is not persisted, the user must select the default each time Eclipse is run anew.

## New Connection Wizard 

The following demonstrates the new connection wizard.

![](https://raw.githubusercontent.com/johnstonskj/jenatool/master/org.johnstonshome.jenatool.help/html/images/jt-new-connection.png)