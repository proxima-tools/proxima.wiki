# Users

*  Download the latest supported Eclipse Modeling package: [`eclipse-modeling-2020-09-M2`](https://www.eclipse.org/downloads/packages/release/2020-09/m2/eclipse-modeling-tools).
*  Install the PROxIMA plugins from the update site: [`http://istvandavid.com/proxima`](http://istvandavid.com/proxima).
  * Uncheck "Group by category" during the installation.

# Developers

### Setting up the environment

* Download the latest supported Eclipse Modeling package: [`eclipse-modeling-2020-09-M2`](https://www.eclipse.org/downloads/packages/release/2020-09/m2/eclipse-modeling-tools).
* Import the plugins from this repository's ```plugins``` folder.
* Generate domain model code.
  *  Automated way: run the ```GenerateMetamodels.mwe2``` generator file in the ```models``` folder of the ```be.uantwerpen.msdl.proxima.metamodels``` plugin.
  *  Manual way: use the ```processmodel.genmodel``` and ```enactment.genmodel``` generator models.

### Recommended development approach

Developing and testing new functionality is carried out on three levels: one base Eclipse, and two runtime Eclipse instances on top of each other:
* Base: Metamodeling and back-end
* Runtime 1: Development of the Sirius GUI and closely related source code (extensions)
* Runtime 2: Testing the tool

This is required because the ```be.uantwerpen.msdl.proxima.modeling``` plugin depends on the ```be.uantwerpen.msdl.proxima.metamodels``` and ```be.uantwerpen.msdl.proxima.commons.bl``` plugins.

* In the base Eclipse, close the ```be.uantwerpen.msdl.proxima.modeling``` plugin. Develop the metamodeling and back-end functionality.
* Set up a default runtime Eclipse and launch it.
* Import the ```be.uantwerpen.msdl.proxima.modeling``` plugin into the runtime Eclipse. Develop the GUI functionality.
* Set up a default runtime Eclipse in your runtime Eclipse and launch it.
* Test the software.