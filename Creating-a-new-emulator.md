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

# Implementing the Integration
### Downloading the DLL and logging in
The first thing to do when integrating the DLL is to download it. Find the code that is creating the main window for the emulator. Shortly after the window has been created, but before the message loop starts, add the following code:
```
#ifdef RETROACHIEVEMENTS
    RA_Init(hWnd);
#endif
```
You'll need to add a `#include` at the top of the file too:
```
#ifdef RETROACHIEVEMENTS
#include "retroachievements.h"
#endif
```
`RA_Init` is going to be one of those multi-line helper functions mentioned earlier, so add a prototype for it in the `retroachievements.h` file:
```
    void RA_Init(HWND hWnd);
```
And a whole bunch of stubs in the `retroachievements.cpp` file:
```
#include "RA_BuildVer.h"

static HWND g_hWnd;

static void CauseUnpause() {}
static void CausePause() {}

static int GetMenuItemIndex(HMENU hMenu, const char* pItemName)
{
    int nIndex = 0;
    char pBuffer[256];

    while (nIndex < GetMenuItemCount(hMenu))
    {
        if (GetMenuString(hMenu, nIndex, pBuffer, sizeof(pBuffer)-1, MF_BYPOSITION))
        {
            if (!strcmp(pItemName, pBuffer))
                return nIndex;
        }
        nIndex++;
    }

    return -1;
}

static void RebuildMenu() 
{
    HMENU hMainMenu = GetMenu(hAppWnd);
    if (!hMainMenu) 
        return;

    // if RetroAchievements submenu exists, destroy it
    int index = GetMenuItemIndex(hMainMenu, "&RetroAchievements");
    if (index >= 0)
        DeleteMenu(hMainMenu, index, MF_BYPOSITION);

    // append RetroAchievements menu
    AppendMenu (hMainMenu, MF_POPUP|MF_STRING, (UINT_PTR)RA_CreatePopupMenu(), TEXT("&RetroAchievements"));

    // repaint
    DrawMenuBar(hAppWnd);
}

static void GetEstimatedGameTitle(char* sNameOut) {}
static void ResetEmulator() {}
static void LoadROM(const char* sFullPath) {}

void RA_Init(HWND hWnd)
{
    // initialize the DLL
    RA_Init(hWnd, UnknownEmulator, RANES_VERSION);
    RA_SetConsoleID(NES); 
    g_hWnd = hWnd;

    // provide callbacks to the DLL
    RA_InstallSharedFunctions(NULL, CauseUnpause, CausePause, RebuildMenu, GetEstimatedGameTitle, ResetEmulator, LoadROM);

    // add a placeholder menu item and start the login process - menu will be updated when login completes
    RebuildMenu();
    RA_AttemptLogin(true);

    // ensure titlebar text matches expected format
    RA_UpdateAppTitle("");
}
```
And after the message loop completes, add the following:
```
#ifdef RETROACHIEVEMENTS
    RA_Shutdown();
#endif
```
`RA_Shutdown()` is a function provided by `RAInterface`, so we don't need to make any further changes to `retroachievements.cpp`.

At this point, the emulator should download the DLL and have the user log in. The menu should be updated to reflect that the user has been logged in. 

### Hook up the menu
Locate the code where the emulator is handling existing menu items and add this block of code:
```
#if RETROACHIEVEMENTS
    if (LOWORD(wParam) >= IDM_RA_MENUSTART &&
        LOWORD(wParam) < IDM_RA_MENUEND)
    {
        RA_InvokeDialog(LOWORD(wParam));
        return 0;
    }
#endif
```
This should allow you to logout/login using the menu, as well as open any of the toolkit windows.

# Load a game
Find the location in the code where the emulator is loading the game data into memory. Determine an appropriate portion of the data to hash (preferably the entire file [excluding any header information], but at a minimum, the executable area of the code). If you're uncertain what data to hash, please consult the RetroAchievements development team.

Add the following code to let the DLL calculate the hash and load the game:
```
#ifdef RETROACHIEVEMENTS
    RA_OnLoadNewRom(pMemory, nMemorySize);
#endif
```
If the hash isn't known to the server, the Unknown Game dialog will be shown. Implement the `GetEstimatedGameTitle` callback in `retroachievements.cpp` to provide a description of the game being loaded - typically this is just the filename without path or extension. Note that `sNameOut` is a pointer to a 64-byte buffer, so use `snprintf` or something similar to prevent overflowing the buffer.
```
static void GetEstimatedGameTitle(char* sNameOut)
{
    const char* ptr = GameInfo->filename;
    if (ptr)
        strncpy(sNameOut, ptr, 64);
}
```
When you load a game, you should now be presented with the Unknown Game dialog showing the filename as the description for the game. If the hash is resolved, you won't see anything happen, but you should be able to open the game's page using the menu item.

If the emulator supports dynamic patching (applying an ips after loading the game), make sure the hash calculation occurs after the ips is applied. Also make sure that the hash algorithm ignores any saved data. The game should resolve correctly whether it's the first time the user plays or the 1000th.
