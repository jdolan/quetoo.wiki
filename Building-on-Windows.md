Building Quetoo on Windows requires a little effort, but should be fairly straightforward for anybody used to development with Visual Studio.

# Prerequisites
* Microsoft Visual Studio 2015 (Community Edition works fine) or greater. Builds have been tested on VS2015 and VS2017. Basically, you need any VS with support for the Clang framework.
* Environment capable of running PowerShell scripts (you could do these by hand but I wouldn't recommend it)
* Windows 7 SP1 or greater is required to build & run, since the framework only works on those versions of Windows.
* Spare time

# Directory Setup
First, we need a clean folder to work with. Make an empty folder - the name is unimportant - to store the project files (for instance, C:\Quetoo_Src\). I recommend not naming it Quetoo if you plan on having both the game and source folders in the same directory.

Inside this folder, we must now checkout three repositories: [Objectively](https://github.com/jdolan/objectively), [ObjectivelyMVC](https://github.com/jdolan/objectivelymvc), and [Quetoo](https://github.com/jdolan/quetoo). Place them in their respective folders, named the same as the repository (this is super important!). Your directory structure will look like this:

    - Quetoo_Src
      - objectively
        - src, etc
      - objectivelymvc
        - src, etc
      - quetoo
        - src, etc

Quetoo and MVC expect this structure, so please don't stray from it. It keeps things simple! All directory/file listings from here-on will be relative to the hypothetical Quetoo_Src directory (such as .\quetoo\src\).

# Prep
Before opening Visual Studio, we have to setup dependencies and set environment variables.

First, the dependencies. In all three folders that were created above, go into the .\\\<project>\\\<project>.vs15\ folders and run the PREPARE_ALL.ps1 script. This will automatically download and initialize dependencies required by the third party libraries. These will only download them once and keep these versions stored locally. Note that because some of the third party libraries are not handled by Quetoo or stored in our repos, it may be possible that some of the links will decay or be unavailable in the future. If that's the case, let us know so we can fix the dependency.

Now, run .\quetoo\Quetoo.vs15\SET_ENV.ps1 - you shouldn't have to run this as an administrator since it only modifies the User environment. Here, you're going to enter the path to where Quetoo is/will be stored - for example, C:\Quetoo. The build tools and debugger will use this to figure out where to store built files and how to run the debugger.

Now, we need to set up the data files for Quetoo. Download the latest MSVC build/installer from [the downloads page](http://quetoo.org/pages/downloads) and extract it to the QUETOO_HOME directory that you decided on earlier. This will create the structure as follows:

    - Quetoo
      - bin
      - share
      - lib
      - etc

Once this is done, run the "quetoo-update.exe" executable in the bin folder to download all of the required files. You should run this periodically to download any new data files that might have been pushed. Keep in mind that updating will wipe all executables and replace them with ones from the latest master build.

## Connect Share With Git
If you intend on doing development on the renderer side of things or wish to contribute maps, etc, you'll definitely want to clone the [Quetoo-Data](https://github.com/jdolan/quetoo-data) repository. Place it alongside the other three source directories mentioned above, so that your directory layout is as follows:

    - Quetoo_Src
      - quetoo
      - objectively
      - objectivelymvc
      - quetoo-data
        - src
        - target

Once your layout matches that, you can now run .\quetoo\Quetoo.vs15\MAKE_DATA_JUNCTION.ps1 - this will create a directory junction for you in your QUETOO_HOME\share directory to the target directory. Now, you can just do a "git pull" in the quetoo-data directory if you want to check for updates to the data. If you've done this, however, *don't run quetoo-update* as it may destroy files inside target and mess up with the git syncing.

# Building
Now that the environment is set up, you're ready to build! There are two solution files that you can use: .\quetoo\Quetoo.vs15\quetoo.sln and .\quetoo\Quetoo.vs15\quetoo_all.sln. The only difference between the two is that quetoo_all also includes Objectively and MVC inside of it (which is why it was important to keep them relative to quetoo), so that's definitely the one you'll want, at least for the first build.

Open it up, and set your active configuration ![active config](http://i.imgur.com/6GYhlNf.png) to your preferred build settings. You can also set this in Build < Configuration Manager. In my case, I set it to Win64 Debug. Generally, you will want the Debug build unless you intend to distribute.

You can now run Build < Build Solution (or F7). Sit back and relax. Hopefully, no errors will crop up. If errors do crop up, poke us on IRC or Discord and we'll see what is up.

If your QUETOO_HOME directory is set via SET_ENV, it will automatically copy the binaries and dependencies out to the proper folders during the build. If you don't, it will only build the files locally and not copy them out anywhere.

# Debugging
Make sure you've run the SET_ENV utility, then debugging should work as normal. Set your startup project to Quetoo (right-click it and click Set as StartUp Project) then go Debug < Start Debugging (or F5) to begin. The other executable projects also have their directories set up to debug.