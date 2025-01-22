MVVM architecture and the MMP messaging mechanism - for interested Delphi developers
-------------------

The entire MMP project was completely rewritten back in June/July 2024 to achieve four aims:
- rearchitect the entire source code to show that MVVM is achievable in Delphi projects.
- prove that 'loose coupling' is achievable in Delphi projects by drastically reducing the number of interdependent units listed in `uses` clauses
- prove that 'loose coupling' is achievable in Delphi projects by drastically reducing the interdependence of object classes on each other.
- implement Dependency Injection where possible.
- achieve all this in two weeks, not two months.

To a large degree, all of the above has been achieved; certainly as a proof of concept, the `MMP` rewrite achieved its goal.
Even more could have been achieved had this approach been adopted right from the start of the project, rather than rewriting an already released product.

Before you start your next Delphi project, you may wish to read these brief notes and study the source code to see if your project could benefit from implementing this architecture from the start.

-------------------

![MVVM](https://github.com/user-attachments/assets/f6b65a02-db7e-4665-a658-3e39acb6b2cb)

MVVM in Delphi - Architecting and Building Model View ViewModel Applications - by John Kouraklis
---------
Firstly, I recommend reading this short 142-page book by John Kouraklis.
Most of this book can be skim-read and is therefore very quick to work through and to digest what its teaching.

He takes a typical two-form Delphi project and adapts it to MVVM with lots of source code explanations in each chapter. This book greatly helps in being able to adapt how we usually view a typical Delphi project and how that differs from a Delphi MVVM application. 

He also introduces an object-to-object messaging system which `MMP` drastically expands on to make it far more comprehensive and powerful, and to make two-way communication possible. This in itself reduces the interdependency between different object classes, as you will see.

All of this allowed me to then introduce Dependency Injection, starting with the .dpr project file which creates, for example, the media player, progress bar and captions forms, which are then passed into the ViewModel, rather than the ViewModel object class creating them in its constructor, as might normally be the case.

MVVM
----
`MMP` implements an MVVM architecture: `M`odel - `V`iew - `V`iew`M`odel.

Because Delphi projects are largely governed by the TForms we create (especially MainForm), I prefer to think of it as View - ViewModel - Model.

![MVVM2](https://github.com/user-attachments/assets/b5bfd6e9-092b-4bdf-adc7-6da454a64a29)

In this V-VM-M architecture:
- `View`: encapsulates every form that is displayed to the user. It doesn't necessarily include MessageBox error messages or confirmations, but it could have done. In the project, all form units are prefixed with `model.` Objects in the View are only permitted to display information to the user (as directed by the `ViewModel`) and to pass the results of user-interaction to the `ViewModel`. The `View` is not permitted to directly communicate with objects in the `Model`. It is not even permitted to know that the `Model` exists. All it knows about is how to display information to the user and how to communicate with the `ViewModel`.
- `ViewModel`: the application's engine. The bulk of the code will be in the `ViewModel`. It is responsible for maintaining the application's "state" and that of the `View` and the `Model`. It is responsible for being the conduit between the `View` and the `Model`, in both directions of dataflow.
- `Model`: the data layer. Responsible for retrieving data from files and databases etc. as instructed by the `ViewModel`. Often this will be at the behest of user-instructions received by the `ViewModel` from the `View`. The `Model` itself knows nothing about the `View`. All it knows is how to retrieve data from external sources and how to communicate with the `ViewModel`.



