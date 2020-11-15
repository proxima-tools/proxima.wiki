# Users

*  Download the latest supported Eclipse Modeling package: [`eclipse-modeling-2020-09-M2`](https://www.eclipse.org/downloads/packages/release/2020-09/m2/eclipse-modeling-tools).
*  Install the PROxIMA plugins from the update site: [`http://istvandavid.com/proxima`](http://istvandavid.com/proxima).
  * Uncheck "Group by category" during the installation.

# Developers

* Download the latest supported Eclipse Modeling package: [`eclipse-modeling-2020-09-M2`](https://www.eclipse.org/downloads/packages/release/2020-09/m2/eclipse-modeling-tools).

* Import the plugins from this repository's ```plugins``` folder.
* Generate domain model code.
  *  Automated way: run the ```GenerateMetamodels.mwe2``` generator file in the ```models``` folder of the ```be.uantwerpen.msdl.proxima.metamodels``` plugin.
  *  Manual way: use the ```processmodel.genmodel``` and ```enactment.genmodel``` generator models.