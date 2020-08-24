## Get The Source Code
First, you need to download the source code. There are multiple ways to do this.
### The GUI way
I personally prefer using [Sourcetree](https://www.sourcetreeapp.com/) which makes it very easy to [switch between branches](https://confluence.atlassian.com/sourcetreekb/branch-management-785325799.html). If you're new to git, this is a great way to get your feet wet.

### The command-line way
You're mostly on your own, buddy.
1. Pull down the source `git clone https://github.com/MicroWrave/tri-plus-ger.git`
2. If you are testing beta builds, check out the appropriate branch, for example `git checkout develop`
3. Open the `tri-plus-ger/` folder in your editor

## Install PlatformIO
Tri+ger source code can be easily built with [PlatformIO which can be installed on top of many text editors and IDEs](https://platformio.org/install/integration) for Mac, Linux, and Windows. Follow installation instructions for your own operating system, environment, editor combo.

### Most Common: Microsoft Visual Studio Code
Simply [add the platformio extension](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide).
1. Select the PlatformIO tab from the sidebar
2. Click **Build** to build the code
3. Or click **Upload** to build and then upload to the Tri-ger using a programmer.

### Less Common: You're working on a command-line only environment such as Raspberry Pi OS Lite
Install [platformio command-line application](https://docs.platformio.org/en/latest/core/installation.html#super-quick-mac-linux), and two vim addons with vundle, [neomake](https://vimawesome.com/plugin/neomake) and [neomake-platformio](https://vimawesome.com/plugin/neomake-platformio).
