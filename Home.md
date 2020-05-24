### UI Task Runner

* Typically **referred to as the Dart thread**.
* Most of the application code we write goes over this thread as being root isolate.
* The UI task runner is where the **engine executes all Dart code for the root isolate**.
* The root isolate is a special isolate that **has the necessary bindings for Flutter to function**.
* This isolate **runs the application's main Dart code**.
* Bindings are set up on this isolate by the engine to schedule and submit frames. For each frame that Flutter has to render.
* The root isolate tells the engine for frame needs to be rendered and then engine synchronise with the root isolate, via vsync, for updating and rendering the frame.
* **Rebuild the widgets** in the application in a build phase.
* Root isolate handles message with **platform plugin messages**.
* Root isolate microtasks and asynchronous I/O (from **sockets, file handles**, etc.).
* It is the **source of truth** for everything **on the screen**.
* Longer task in this thread causes missing frames and janks on the screen.
