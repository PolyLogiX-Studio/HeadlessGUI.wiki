# FAQ

### Why do you need my Neos Login Info? Isn't that unsafe?
* Your Neos Login must be passed to the clients config.json file for the Headless Core to connect to the server, and for HeadlessCore to talk to the NeosAPI. OAuth would be preferable but is not implimented on neos's end at this time. If you have any security concerns HeadlessCore is Open Source and all the code is available. If you do not trust the compiled releases you may compile the program yourself with Electron-Compile or run the program uncompiled with `npm start`, This will require you run `npm install` first to fetch dependencies

Once OAUTH is implemented in Neos, this requirement will be removed

### Can you add X to the program?
* Yes! Direct all Feature Requests to the [Issues](/bombitmanbomb/HeadlessCore/issues) page as a Feature Request
### I want to work on my own code, How do i go about this?
* The easiest way to do so would be to download the source code to a folder, open a command prompt, and type `npm install` which will fetch all the needed dependencies. For a list of guidelines look at [Contributing.md](/bombitmanbomb/HeadlessCore/blob/master/CONTRIBUTING.md)