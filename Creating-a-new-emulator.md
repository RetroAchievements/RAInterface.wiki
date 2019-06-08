The first step to enable an emulator for RetroAchievements is to locate an open source emulator to extend. This wiki shows how the fceux emulator was extended to support RetroAchievements. Similar steps can be applied to other emulators.

# Clone the existing source
First, clone the original emulator (fceux) into a directory called `RANes`. Then rename the `origin` remote git reference to `vendor`. We'll use `origin` for our local repository later.
```
$ git clone https://github.com/TASVideos/fceux/ RANes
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
$ git submodule init
$ git submodule update
$ cd RAInterface
$ git checkout RAIntegration.0.75
```

The very last line ensures the emulator version is tied to a specific integration version. You should always use the tag associated to the most recent [release](https://github.com/RetroAchievements/RAInterface/releases).

# Update the project build files
To make updating from the original emulator easier in the future, we're going to make all RetroAchievements specific changes isolated. The first step of this is to create separate build configurations where we can define our compilation constant and pre/post build commands. 