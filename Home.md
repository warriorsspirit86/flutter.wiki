### Flutter Engine

By referring to flutter's office web portal, flutter is Google’s UI toolkit or an SDK for building high quality natively compiled applications for mobile, web, and desktop from a single codebase. While stated so, flutter can run on Android and iOS. Flutter is the native UI toolkit for google's upcoming Fuchsia OS. Flutter is at an experimental state to run on Windows and Linux OS as well. So, it pretty much covers a wide range of devices.
Flutter is Google's **mobile app SDK**  for crafting high-quality native interfaces in record time. Flutter works with existing code, is used by developers and organizations around the world, and is free and open source.

It implements Flutter's core libraries, including animation and graphics, file and network I/O, accessibility support, plugin architecture, and a Dart runtime and compiles toolchain.

Flutter is a fully open-source project.

* Each of the application gets there own engine
* And so each app has such four task runner associated with it
* Task runner may run in the same thread or individual separate thread is totally dependent upon how it is built.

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

### GPU Task Runner

* Executes tasks that need to access the GPU.
* The layer tree created by the Dart code on the UI task runner can be used to render a frame using OpenGL, Vulkan, software or really any other backend configured for Skia.
* Components on the GPU task runner take the layer tree and construct the appropriate GPU commands.
* The GPU task runner are responsible for setting up all the GPU resources for a particular frame. This includes talking to the platform to set up the framebuffer, managing the surface lifecycle, and ensuring that textures and buffers for a particular frame are fully prepared.

Depending on how long it takes for the layer tree to be processed and the GPU to finish displaying the frame, the various components of the GPU task runner may delay scheduling of further frames on the UI thread. Typically, the UI and GPU task runners are on different threads. In such cases, the GPU thread can be in the process of submitting a frame to the GPU while the UI thread is already preparing the next frame. The pipelining mechanism makes sure that the UI thread does not schedule too much work for the GPU.

Since the GPU task runner components can introduce frame scheduling delays on the UI thread, performing too much work on the GPU thread will cause jank in Flutter applications. Typically, there is no opportunity for the user to perform custom tasks on this task runner because neither platform code nor Dart code can access this task runner. However, it is still possible for the embedder to schedule tasks on this thread. For this reason, it is recommended that embedders provide a dedicated thread for the GPU task runner per engine instance.
