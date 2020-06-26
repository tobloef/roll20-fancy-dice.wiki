# This document is currently a draft!

You can skip some of these steps if you're already familiar with GitHub and Chrome extension development. I encourage you to set everything up yourself, but if you end up creating some cool dice and can't figure out how to do the stuff with the code, let me know and we will figure something out.

## 1. Clone the repository
Download the code as a [.zip file](https://github.com/tobloef/roll20-fancy-dice/archive/master.zip) or clone it with git. I recommend the [GitHub Desktop](https://desktop.github.com/) client.

![](https://i.imgur.com/bhEPVsU.png)

![](https://i.imgur.com/bhEPVsU.png)

## 2. Install the dependencies

You will need [Node.js](https://nodejs.org/en/download/) and NPM (comes bundled with Node.js), as well as [Python 2.7](https://www.python.org/downloads/release/python-2718/).

After installing Node.js and Python, open up a command line and navigate to the folder you cloned the repository into. Then run the command `npm install` to install everything needed to build the project. It may take a while for the command to finish. It's okay if some warnings appear, as long as there are no errors.

![](https://i.imgur.com/cDHmygU.png)

## 3. Build the extension

You can now try to build the Chrome extension to make sure everything works. Use the command `npm run build` and wait for it to finish. If no errors show up and it looks something like the screenshot below, but with a lot more green text, then everything worked.

![](https://i.imgur.com/M5u4n5E.png)

## 4. Install the extension in Chrome

Go to the url `chrome://extensions/` and enable Developer mode in the top right corner. Then click the "Load Unpacked" button in the top left corner and select the `build` folder inside `roll20-fancy-dice`. You now have the development version of the extension installed and create a new build of the extension you can click the "Reload extension" button and then refresh Roll20 to use your new version.

![](https://i.imgur.com/mZM9DTh.png)

## 4. Add a new dice from a template
## 5.a Modify the dice with Blender
## 5.b Modify the dice with Photoshop
## 6. Test the extension
## 7. Submit a Pull Request