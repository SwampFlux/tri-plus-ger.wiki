## Step 1: Get The Source Code
First, you need to download the source code. There are multiple ways to do this.
### The GUI way
I personally prefer using [Sourcetree](https://www.sourcetreeapp.com/) which makes it very easy to [switch between branches](https://confluence.atlassian.com/sourcetreekb/branch-management-785325799.html). If you're new to git, this is a great way to get your feet wet.

### The command-line way
You're mostly on your own, buddy.
1. Pull down the source `git clone https://github.com/MicroWrave/tri-plus-ger.git`
2. If you are testing beta builds, check out the appropriate branch, for example `git checkout develop`
3. Open the `tri-plus-ger/` folder in your editor

## Step 2: Install PlatformIO
Tri+ger source code can be easily built with [PlatformIO which can be installed on top of many text editors and IDEs](https://platformio.org/install/integration) for Mac, Linux, and Windows. Follow installation instructions for your own operating system, environment, editor combo.

### Most Common: Microsoft Visual Studio Code
Simply [add the platformio extension](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide).

### Less Common: You're working on a command-line only environment such as Raspberry Pi OS Lite
Install [platformio command-line application](https://docs.platformio.org/en/latest/core/installation.html#super-quick-mac-linux), and two vim addons with vundle, [neomake](https://vimawesome.com/plugin/neomake) and [neomake-platformio](https://vimawesome.com/plugin/neomake-platformio).

## Step 3: Build & Upload
How you build will depend on which environment you've set up. You can choose an environment that matches the programmer you're using to shorten the build time. Many common programmers were added to make uploading quick and easy for a variety of hardware. [Read more about programmers on the platformIO website](https://docs.platformio.org/en/latest/platforms/atmelavr.html?highlight=programmer#upload-using-programmer).

### The GUI way
Select the PlatformIO tab from the sidebar and click either
- **Build** to build the code
- **Upload** to build and then upload to the Tri-ger using a programmer.

### The command-line way
navigate to the `tri-plus-ger/` folder and run either
- `platformio build`
- `platformio upload`

