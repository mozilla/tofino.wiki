This prototype uses the process architecture that Electron mandates (see http://electron.atom.io/docs/v0.37.2/tutorial/quick-start/). That is a main process with no UI, multiple UI processes for top-level windows and multiple processes for web-content views.

It should be possible to switch to other rendering engines and maintain this overall architecture, the Graphene project for example intends to be a drop-in replacement for Electron using Servo as a renderer (https://github.com/servo/servo/issues/7379#issuecomment-189947770). Doing so requires implementing the APIs used to open windows, display web views and communicate with the OS and FS. That means either including Node with V8 and writing modules that match Electron's or using a different JS engine and providing equivalents to the Node built-in modules and a way to compile any binary Node modules that are included in the prototype.

#Main process#

The main process runs for the lifetime of the application and displays no UI. It is up to the main process to open any UI needed for the application and provide any background services that the application requires. When started a JavaScript file is run in the process and is responsible for starting everything necessary. The script has access to node APIs for accessing things like the filesystem, operating system and opening network connections.

#UI processes#

Each top-level window opened currently runs in a separate process and has full access to node APIs for accessing the file and operating systems. The prototype will likely not rely on UI processes being in different processes and there may be performance benefits to switching to a single processes for all top-level windows. This could also be the same process as the main process.

#Content processes#

Every web view is loaded in a separate content process. Webpages run in a sandboxed fashion with no access to the OS and filesystem however it is possible to load minimal JS in the content process that can send and receive messages from the other processes and access the webpages.

##Inter-process communication##

Communicating between the processes happens through IPC. Electron provides APIs for this in the webContent, ipcMain and ipcRenderer modules. We might choose to wrap these to make switching to other IPC methods easier. We may want to do this regardless since the webContents module relies on Electron's remote module which uses a lot of synchronous messaging and may be a performance problem.

##Including web views##

Electron allows us to embed web views in the UI using the `<webview>` tag. We are almost certainly going to be wrapping this with a <web-view> tag because of an incompatibility with React. This means that if we were switching to a different platform we might just need to roll in a different <web-view> tag to create whatever that platform provides.