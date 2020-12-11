The following quickstart guide walks you through the basic modeling scenarios of PROxIMA.

Contents:
* [Preparation](https://github.com/david-istvan/proxima/wiki/Quickstart#preparation)
* [Modeling processes and the FTG](https://github.com/david-istvan/proxima/wiki/Quickstart#modeling)
* [Validation](https://github.com/david-istvan/proxima/wiki/Quickstart#validation)

# Preparation
## Creating the project
PROxIMA was built with Eclipse Sirius. Therefore, to work with it, a Sirius Modeling project has to be created first. Switch to the _Modeling_ perspective of your Eclipse instance, and create a new _Sirius > Modeling project_. Give it a name and press _Finish_.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep01.png)

## Enabling the formalisms and representations
The _Model Explorer_ on the right will show the minimal Sirius Modeling project created. In order to work with the PROxIMA, you have to enable its domain model and its representations. Double click the `representations.aird` file in order to do so.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep02.png)

In the _Models_ section, press _New_, and select the `processmodel` formalism.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep03.png)

As a result, the PROxIMA representations will be listed in the _Representations_ section.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep04.png)

To enable these, click on the _Process Modeling (disabled)_ element, and click _Enable_ on the right side.

In the _Model Explorer_, expand the `.processmodel` file. A set of representations are now ready to be used for modeling the process and its surroundings.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep05.png)


* Modeling
  * Create new process
  * Activities, objects, compound activities
  * Transformations, formalisms
* Validation
