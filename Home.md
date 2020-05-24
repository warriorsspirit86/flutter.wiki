### What is Flutter

Flutter is Google’s UI toolkit or an SDK for building high quality natively compiled applications for mobile, web, and desktop from a single codebase. While stated so, the flutter app runs on Android and iOS mobile devices. Flutter is the native UI toolkit for google's upcoming Fuchsia OS. Flutter is at an experimental state to run on Windows and Linux OS as well. Flutter is a open source project and covers a wide range of devices.

It implements Flutter's core libraries, including animation and graphics, file and network I/O, accessibility support, plugin architecture, and a Dart runtime and compiles toolchain.

### Infrastructure

* Hot reloading (where you can see your code changes reflected quickly on the UI screen by only updating the change delta to the device.
* Well supported development in IDEs like Android studio as well as Visual studio code. And both of these are freely available.

* API doc: https://api.flutter.dev/
* Documentations: https://flutter.dev/docs
* Pretty much everything needed for app developer to work on modern app development and that too efficiently
* Install from IDE or from the command line
* Flutter doctor to inspect flutter infrastructure details in host machine
* Tools to check performance, memory
* Debugger and logging
* Developer can get wide range of flutter and dart packages from pub.dev or even they can submit new packages over there.

### Flutter architecture
![](https://flutter.dev/assets/resources/diagram-layercake-73512ded89f7df8301f622c66178633f04f91187822daf1ddff0d54b2d2676dc.png)

The Flutter Engine is a portable runtime. It implements Flutter's core libraries, including animation and graphics, file and network I/O, accessibility support, plugin architecture, and a Dart runtime.

The core of flutter's engine is Skia, a 2D graphics rendering library, and Dart, a VM for a garbage-collected object-oriented language, and hosts them in a shell. Different platforms have different shells, for example we have shells for Android and iOS. We also have an embedder API which allows Flutter's engine to be used as a library.

**The shells** implement platform-specific code such as communicating with IMEs (on-screen keyboards) and the system's application lifecycle events.

**The Dart VM** implements the normal Dart core libraries, plus an additional library called d_art:ui to provide low-level access to Skia features_ and the shell. The shells can also communicate directly to Dart code via Platform Channels which bypass the engine.

### Threading
**Overview**
The Flutter engine does not create or manage its own threads. Instead, it is the responsibility of the embedder to create and manage threads (and their message loops) for the Flutter engine. The embedder gives the Flutter engine task runners for the threads it manages. In addition to the threads managed by the embedder for the engine, the Dart VM also has its own thread pool. Neither the Flutter engine or the embedder have any access to the threads in this pool.

**Task Runner Configuration**
Embedder creates task runner for flutter engine needed and passes the four task runner reference to Flutter engine. The engine does not care if the references are to the same task runner, or if multiple task runners are serviced on the same thread. For optimum performance, the embedder should create a dedicated thread per task runner and these task runner does and remains consistent throughout the life cycle.

The main task runners are:
* Platform Task Runner : Embedded considers it as main threads and is associated to platform main thread. Interacting with the Flutter engine in any way must happen on the platform thread.being the thread on which the embedder interacts with the engine after it is launched, this task runner also executes any pending platform messages. This is handy because accessing most platform APIs is only safe on the platform’s main thread.
* UI Task Runner: Root isolate runs as the main thread in the native platform and the thread where all of our dart code runs by default.
* GPU Task Runner: GPU specific tasks and rendering jobs.
* IO Task Runner: More expensive most of the IO tasks are handled over here.


### Flutter Engine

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
