The first step to enable an emulator for RetroAchievements is to locate an open source emulator to extend. This wiki shows how the fceux emulator was extended to support RetroAchievements. Similar steps can be applied to other emulators.

# Creating a repository
### Clone the existing source
First, clone the original emulator (fceux) into a directory called `RANes`. Then rename the `origin` remote git reference to `vendor`. We'll use `origin` for our local repository later.
```
$ git clone https://github.com/TASVideos/fceux/ RANes
$ cd RANes
$ git remote rename origin vendor
```

Next, create a new branch: `source`. This will contains only the source emulator code. RetroAchievements code should never be put into this branch. We aren't going to do anything with this now, but it's important to have for later.
```
$ git checkout -b source
```

Then, create another new branch: `RANes`. We'll use this branch to add the integration changes, then merge it to `master`. `master` will contain the RetroAchievements releases, and `source` will be used in the future to pick up changes made in the original emulator repository.
```
$ git checkout master
$ git checkout -b RANes
```

Finally, add the `RAInterface` submodule so the build can access the code and tools.
```
$ git submodule add https://github.com/RetroAchievements/RAInterface.git
$ cd RAInterface
$ git checkout RAIntegration.0.75
```

The very last line ensures the emulator version is tied to a specific integration version. You should always use the tag associated to the most recent [release](https://github.com/RetroAchievements/RAInterface/releases).

### Update the project build files
To make updating from the original emulator easier in the future, we're going to make all RetroAchievements specific changes isolated. The first step of this is to create separate build configurations where we can define our compilation constant and pre/post build commands. 

Open the solution for the emulator in Visual Studio. Do a build just to make sure you have all the dependencies identified.

Open the Configuration Manager.
* Select `<New...>` from the Active Solution dropdown
* Name it "`RA-Debug`" and copy the settings from "`Debug`". 
* Repeat by copying "`RA-Release`" from "`Release`".

Open the Project Settings dialog
* For `RA-Debug` and `RA-Release`:
  * Change the Target Name to the desired RetroAchievements emulator name (i.e. `RANes`) in General
  * Add `RETROACHIEVEMENTS` to the Preprocessor Definitions in C/C++ > Preprocessor
  * Add `winhttp.lib` to the Additional Dependencies in Linker > Input
  * Add the following to the Pre-Build event (relative paths may need to be updated)
    ```
    $(ProjectDir)..\RAInterface\MakeBuildVer.bat $(ProjectDir)..\src\RA_BuildVer.h RANes RANES
    ```
    The second parameter is the git tag prefix, and should match the emulator name. The third parameter is an all-caps prefix used for generating the `#define`s.
  * Add the following to the Post-Build event (relative paths may need to be updated):
    ```
    $(ProjectDir)..\RAInterface\CopyOverlay.bat $(TargetDir)
    ```
* Add "`RA_BuildVer.h`" to the `.gitignore` file, as well as any new output files created as a result of changing the Target Name.

### Create an editor config
It's important to keep whitespace consistent with the source, so if an `.editorconfig` doesn't exist in the root source directory (or possibly the repository root directory), create one and set the values appropriately to match the source.
```
# More info: http://EditorConfig.org
root = true

# * here means any file type
[*]
end_of_line          = crlf
insert_final_newline = true

# latin1 is a type of ASCII, should work with mbcs
[*.{h,cpp}]
charset                  = latin1
indent_style             = tab
indent_size              = 4
trim_trailing_whitespace = true
```
Then use "Add Existing Item" to associate the `.editorconfig` to the Solution.

### Add integration stubs
We want the RetroAchievements changes to the main source files to be as minimal as possible. In that regards, we're going to create a single `.cpp` file to contain anything that calls into `RAInterface` using more than one or two lines of code.

Create two files in the source directory (usually in the root source folder, but find somewhere appropriate). Try to match the naming convention of other files in that directory. For RANes, we've chosen `src/retroachievements.cpp` and `src/retroachievements.h`.

Initially, `retroachievements.h` should only contain an `#include` for the `RA_Interface.h` file:
```
#ifndef __RETROACHIEVEMENTS_H_
#define __RETROACHIEVEMENTS_H_

#include "../RAInterface/RA_Interface.h"

#endif __RETROACHIEVEMENTS_H_
```

And `retroachievements.cpp` only has an `#include` for `retroachievements.h`:
```
#include "retroachievements.h"
```

Add `retroachievements.cpp` and `RAInterface\RA_Interface.cpp` to the project.

Using the file properties dialog, exclude both from all configurations except the new `RA-Debug` and `RA-Release` configurations added above.

Open `retroachievements.cpp` and press Ctrl+E, Ctrl+D to reformat the file to match the .editorconfig settings

Open `retroachievements.h` and press Ctrl+E, Ctrl+D to reformat the file to match the .editorconfig settings
