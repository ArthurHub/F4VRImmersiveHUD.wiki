## Runtime Requirements
- [F4SE/VR](https://f4se.silverlock.org/)
- [VR Address Library for F4SEVR Plugins](https://www.nexusmods.com/fallout4/mods/64879)

## Development Requirements
- [CMake](https://cmake.org/)
- [Vcpkg](https://github.com/microsoft/vcpkg)
  - `git clone https://github.com/microsoft/vcpkg.git`
  - run `bootstrap-vcpkg.bat`. Example: `C:\github\vcpkg\bootstrap-vcpkg.bat`
  - Set environment variable `VCPKG_ROOT`. Example: `setx VCPKG_ROOT "C:\github\vcpkg"`
- [Visual Studio Community 2022](https://visualstudio.microsoft.com/)
  - Desktop development with C++

## Building
Clone repo and setup CommonLibF4 submodule:
```
git clone https://github.com/ArthurHub/F4VRImmersiveHUD.git
cd F4VRImmersiveHUD
git submodule update --init --recursive
```

Create VS2022 solution:
```
cmake --preset default
```
- Open `.../Fallout-4-VR-Body/build/ImmersiveHUD.sln` in VS2022.
  - Build and debug in VS as usual
  - Any project changes should be done in `CMakeLists.txt`
- see `CMakeUserPresets.json.template` to customize presets by providing path for post-build event.
  - Use `cmake --preset custom`

Build and package:
```
cmake --preset default
cmake --build buildvr --config Release
```
- Will automatically create a 7zip package of the mod in `build/package`

---

## Tips

- Check those wikis
  - [Skyrim CommonLib - Getting Started](https://github.com/Ryan-rsm-McKenzie/CommonLibSSE/wiki/Getting-Started) 
  - [Skyrim CommonLib - Query and Load](https://github.com/Ryan-rsm-McKenzie/CommonLibSSE/wiki/Query-and-Load)

- Logs are found in `%USERPROFILE%\Documents\My Games\Fallout4VR\F4SE`
  - `ImmersiveHUD.log` for mod logs
  - `crash-<date time>.log` for crash logs

- To be able to attach debugger and use breakpoint see [Modding Tip: Attaching a Debugger to a Steam Game](https://theartofdev.com/2025/08/04/modding-tip-attaching-a-debugger-to-a-steam-game/)
  - Get latest [Steamless](https://github.com/atom0s/Steamless/releases)
  - Unpack `Fallout4VR.exe` (use default settings)
  - Rename `Fallout4VR.exe.unpacked.exe` to `Fallout4VR.exe`
  - Add `-ForceSteamLoader` argument when running the game via `f4sevr_loader.exe` (or you will get buffout was loaded too late)

- Open win environment variables edit using `rundll32.exe sysdm.cpl,EditEnvironmentVariables`

- Don't keep more than one `.dll` file in the `...\F4SE\Plugins` folder. For example, if you're backing up `mod.dll`, avoid renaming it to `mod_org.dll` in the same folder. This is because `F4SEVR` loads all `.dll` files in the directory, which results in the plugin being loaded twice. It appears to load plugins in alphabetical order, so `mod_org.dll` will be loaded after `mod.dll`, potentially causing issues and making it unclear why your code isn't running.
