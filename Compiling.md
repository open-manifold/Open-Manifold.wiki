Open Manifold requires SDL2 2.0.18 or later, SDL_Image and SDL_Mixer 2.6.0 or later to be installed and usable by the system in order to be built, along with a C++ compiler that supports at least [the C++ 17 standard](https://en.cppreference.com/w/cpp/17).

The source uses a standard Makefile, so assuming that you've already installed and configured the necessary tools/libraries, compiling should be as simple as cloning the repository and typing `make`:

```bash
git clone https://github.com/open-manifold/Open-Manifold.git
cd Open-Manifold
make
```

The resulting executable will be placed in the `bin` folder, which will be created automatically. In order to run the game, you'll need to copy over the `res/assets` folder into `bin`, and then copy the `release` folder's contents into `bin/assets`; the command `make install` will do both of these for you.

Note that the data in the `release` folder does not fall under the same license as the engine itself (see [Legal Stuff](Legal%20Stuff) for more information).

# Windows

[g++](https://gcc.gnu.org/) via [MinGW](https://osdn.net/projects/mingw/) is recommended for compiling. Building with [Visual Studio](https://visualstudio.microsoft.com/) has not been tested, and no project file for it is provided.

The SDL2 runtime binaries must be copied into the same directory as the game executable in order to run, `make install` does this automatically if it detects it's running under Windows. These binaries are included in the `res/dll` folder, but can also be acquired from [SDL's website](https://www.libsdl.org/download-2.0.php) or compiled manually if desired.

The required files are:

- SDL2.dll
- SDL2_image.dll
  - libpng16-16.dll
- SDL2_mixer.dll
  - libogg-0.dll
  - libvorbis-0.dll
  - libvorbisfile-3.dll

# Linux

Many Linux distributions have [g++](https://gcc.gnu.org/) preinstalled by default, and the ones that don't can easily install it using their package manager. Any version past 8.1 (released <span dir="">\~</span>2018) should be sufficient; you can check the version by opening a terminal and running `g++ --version`.

The SDL2 developement libraries can also be installed using the package manager, though the exact command differs depending on what your distro is based on:

- **Debian:** `apt-get install libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev`
- **Arch:** `pacman -S sdl2 sdl2_image sdl2_mixer`
- **Fedora:** `yum install SDL2 SDL2-devel SDL2_image SDL2_image-devel SDL2_mixer SDL2_mixer-devel`
- **Other:** Refer to the documentation of your package manager or distro.

### Raspberry Pi

Building for the Raspberry Pi is identical to building under Linux (specifically Debian, as Raspberry Pi OS and its derivatives are based on it). However, as of this writing, the latest version of Raspberry Pi OS is based on Debian Bullseye, which supplies a version of SDL2 that's too old for Open Manifold to use. To fix this, you will need to [manually compile and install the latest version of SDL2](https://forums.raspberrypi.com/viewtopic.php?t=58180), and set the `LDFLAGS` parameter in `make` to point to it.

# macOS

macOS (both Intel-based and ARM/Apple Silicon-based) should be able to compile Open Manifold, but this has not been tested due to a lack of available hardware. As you can probably guess, no [Xcode](https://developer.apple.com/xcode/) project files are provided.

# Release Package

By calling `make` with the target of `pkg`, you can create a ZIP file used for release versions. The command will build a fresh executable, and then packages it into a ZIP file using [7zip](https://www.7-zip.org/). The ZIP will also include the contents of the `res/assets` folder, as well as a folder named `release` that contains game data (levels, default sounds, and the like). If ran under Windows, it also includes the SDL2 libraries, stored in `res/dll`.

Note that the `make pkg` target assumes it is running in a Bash shell; running `make pkg` in the Windows command line will not work.