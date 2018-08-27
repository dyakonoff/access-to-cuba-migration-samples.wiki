Now you have the full freedom to enhance your application further. CUBA Platform doesn't restrict modifications of the generated source code and even the source code of the platform. You can also integrate any 3rd party technology existing in the vast Java universe.

Of course, CUBA Platform is not a silver bullet and we’d still have to do some homework to get our CUBA application to the level that would allow it to replace our legacy Access database completely. But CUBA gave us a solid foundation of a functional application with all domain-level objects, ability to do: CRUD operations, searches, logging, authentication, audit, universal REST API, scheduled tasks and many more from the very beginning.

So, what are the steps that could be done next, after getting the CUBA application up and running?

First, we need to update our UI screens to make them familiar for our users and provide functionality above just plain search, browse and edit fields. And CUBA has perfect tools for this task! We can edit UI layout visually and polish screens up to look similarly to the original screens from the Access application.

![cuba-gui-screen-editor](images/cuba-gui-screen-editor.png)

Next, we need to create reports. And again, CUBA Platform comes to the rescue. It has a report engine called [YARG](https://github.com/cuba-platform/yarg) with charts and big number of supported document formats right out of the box. Reports could be designed using templates in MS Office formats, which are familiar to most business users. So besides reports that we could build for them, users can make their own custom ones as they used to do in MS Access.

As for custom business logic required in the app, it can be placed into screen controllers or middleware Java beans just as in any conventional Spring application. Now, after the migration we can easily introduce new features that are common for all Java enterprise applications’ but are hardly available for an Access app. In many cases we won’t need to implement such features from scratch but rather can get them out off the shelf at [CUBA Marketplace](https://www.cuba-platform.com/marketplace).

## Further readings and tutorials

* [CUBA platform documentation](https://www.cuba-platform.com/documentation)
* [CUBA platform tutorials](https://www.cuba-platform.com/tutorials)
* [CUBA platform Webinars](https://www.cuba-platform.com/webinars)
* [Official youtube channel](https://www.youtube.com/channel/UCEmWc8OwhgHnAV7vVVxtglQ)


[Home](Home)