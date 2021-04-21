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

In the _Models_ section, press _New_, and select the `proxima` formalism. (The figure below is obsolete! The root metamodel previously called `processmodel` has been renamed to `proxima`.)

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep03.png)

As a result, the PROxIMA representations will be listed in the _Representations_ section.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep04.png)

To enable these, click on the _PROxIMA (disabled)_ element, and click _Enable_ on the right side.

In the _Model Explorer_, expand the `.proxima` file. A set of representations are now ready to be used for modeling the process and its surroundings.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/prep05.png)

# Modeling

## Creating a new process

To start modeling processes, create a [Process tree](https://github.com/david-istvan/proxima/wiki/List-of-representations#process-tree) represenatation, and FTG representation.

In the Process tree, create a new element, i.e., a new Process model by selecting the _Create new Process Model_ from the context menu.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling01.png)

Give it a name in the Properties > Semantic view. (If the Properties view is not open by default, go to Window > Show View > Other.., type "Properties", and select General > Properties. This is a standard Eclipse mechanism.

The new process model will show up in the Model Explorer. The process-specific representations can be activated on it.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling02.png)

Create a new Process View. A modeling canvas will open up, with a toolbar on the right. Let's model a simple process.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling03.png)

Apart from the canvas, the newly created elements are showing up on the left side, in the Model Explorer too. Use the _Properties > Semantic_ view on the bottom to access the properties for the active elements on the canvas.

## Modeling the FTG

The FTG can be modeled either in the FTG view, or, alternatively, alongside the process. In order to achieve the latter, enable the _Formalisms_ layer in the process modeling view. (Click the canvas to make the PROxIMA model the active element. The top menu will then show the button you need.)

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling04.png)

The palette on the right side now shows FTG-specific elements too.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling05.png)

Extend the previously modeled process by adding objects to it, and create a minimalistic FTG to type the process.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling06.png)

Modifying the FTG in this view will obviously propagate the changes to the dedicated FTG view too. Just like you created the ProcessTree view, right click on the Proxima Model to create the FTG View under "New Representations".

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling07.png)

## Typing

The reason to model the FTG alongside with the process, in one single view, is that the _Typed by_ relations can be defined only in the process view in a graphical form.

There are two convenience views, however to help with this issue: the [Activity typing table and the Object typing table](https://github.com/david-istvan/proxima/wiki/List-of-representations#activity-typing-table-and-object-typing-table).

Activate them on the _Proxima Model_. (Not on the Process view!)

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling08.png)

You will see two tables with activities and objects in their rows, and transformations and formalisms in their columns, respectively. Move them around to a comfortable position.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling09.png)

These tables are editing tables. That is, they allow to modify their content and express typing relationships this way. Let's extend the previous model by a new _trace model_ and corresponding _Trace formalism_.


![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling10.png)

Now define the typing between these two by clicking the `[process1.transformationTrace, trace]` cell in the Object typing table, and putting an `X` there.


![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling11.png)

The typing relation will be persisted and propagated to every view.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling12.png)

## Compound activities

There are three types of activities supported by PROxIMA. _Manual and automated activities_ are atomic ones, and always typed by transformations of the FTG. _Compound activities_ are abstractions of multiple, coupled activities, and are typed by processes. A process, is just a fairly large and complex transformation, after all. To represent sub-processes, compound activities can be used.

Let's modify the model by introducing a compound activity. In order to properly type it, a new process instance will be required too. Create this in the Process Tree, presented in the first step of this tutorial. After creating the compound activity and the new process, the activity now can be typed by the process. This is currently achieved by clicking on the compound activity, and looking up its typing information in Properties > Semantic > Typed by.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling13.png)

Now, double clicking the compound activity will open up the typing process' view. If there is no such view yet, the editor will suggest to create one.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling14.png)

A new process view opens up automatically:

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/modeling15.png)


## Validation
Process models and the FTG can be validated by right clicking on the canvas and selecting the _Validate diagram_ menu. Warnings and Errors are presented in the Problems view, if there are any.

The recently created empty process will yield multiple errors:

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/validation01.png)

Adding an Initial node, an Activity, and a Final node will make this errors disappear after a new validation.

![](https://github.com/david-istvan/proxima/blob/master/doc/manual-figures/validation02.png)

Some new errors appear, which can be fixed by connecting the process, and typing the activity as discussed before.

For a complete list of validation rules, consult [THIS](https://github.com/david-istvan/proxima/wiki/Validation-rules) page.