# Crystall Metal

Draws Minecraft: Java Edition with Apple's Metal, without OpenGL in between. With shader packs. It is the renderer of [Crystall](https://github.com/Nichtpio1/crystall-ios), the Minecraft launcher for iPhone and iPad, and there is a version for Macs.

![The Crystall shader on Minecraft 1.21.11, drawn with Metal](pictures/shader.jpg)

![Without a shader pack](pictures/metal.jpg)

*Beta. Back up your worlds before you try it.*

## Get it

- **iPhone and iPad:** it is part of [Crystall](https://nichtpio1.github.io/crystall-ios/). Nothing else to install.
- **Mac:** download the file for your Minecraft from [Crystall Metal for Mac](https://github.com/Nichtpio1/crystall-ios/releases/tag/metal-mac) and put it into the `mods` folder (Fabric, macOS 13 or newer), or let Crystall for Mac do it. The Mac version was tested on GitHub's Macs, not yet by many people.

## What works where

| Minecraft | How | Shader packs |
| --- | --- | --- |
| 1.21.6 to 1.21.11 | Fabric mod (`mods/crystall-metal`) | yes |
| 26.1 to 26.3 | Mac: Fabric mod. iPhone and iPad: Java agent, no Fabric needed (`mods/crystall-metal-26`) | yes |
| 26.4 | The same | not yet |
| Older versions, iPhone and iPad only | Crystall GL: OpenGL translated to Metal (`mods/crystall-gl`) | through Iris or OptiFine, or with the built-in Crystall shader |

It does not run together with Sodium, Iris or other mods that draw the game themselves.

## What is in here

| Folder | What it is |
| --- | --- |
| `mods/crystall-metal/src` | The mod: Minecraft's graphics device, made for Metal, plus the shader pack loader |
| `mods/crystall-metal/native` | The engine: a Metal thread (`crystall_metal.mm`) and the translation GLSL → SPIR-V → Metal (`translate.cpp`) |
| `mods/crystall-metal/vulkan` | The same engine with Vulkan, for Crystall for Android |
| `mods/crystall-metal-26` | The version for Minecraft 26.1 and later |
| `mods/crystall-gl` | OpenGL on top of Metal, for older versions |
| `mods/crystall-shader` | The Crystall shader pack |
| `scripts/metal_engine.sh` | Builds the libraries for iPhone and iPad |

## Build it

You need a Mac with Xcode, CMake, Python 3, Java 21, Gradle 9.2, and Java 25 for Minecraft 26.x (its folder in `JAVA_HOME_25_ARM64`).

The mod for Macs, with the engine inside:

```sh
cd mods/crystall-metal
bash mac.sh tools ~/metal-tools        # once, takes some minutes
bash mac.sh "$PWD/../../out" ~/metal-tools
```

The libraries for iPhone and iPad (Crystall loads them, they are not an app):

```sh
mkdir -p out
bash scripts/metal_engine.sh "$PWD/out" "$(xcrun --sdk iphoneos --show-sdk-path)"
```

Only the Java part (`gradle build` in `mods/crystall-metal`) and the shader pack (`python3 mods/crystall-shader/make.py zip crystall.zip`) also build on Windows and Linux.

No Mac? Fork the repo: GitHub builds everything, see [the workflow](.github/workflows/build.yml). `test.sh` in each folder plays real Minecraft and takes pictures. Crystall uses it for its tests.

## Help

Bug reports and pull requests are welcome. For a bug, write down your device, the Minecraft version, the shader pack, and add a picture if something looks wrong. Most of the code was written with Claude, an AI, and tested on real devices and GitHub's Macs.

## License

[GPL 3.0 or later](LICENSE): use it, change it, share it, but keep it open. The name "Crystall" and its icon are not part of that: give a changed version its own. The [rules for forks](https://github.com/Nichtpio1/crystall-ios/blob/main/FORKS.md) of Crystall apply here, too. No piracy.

Parts by others: [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross) and [shaderc](https://github.com/google/shaderc) (Apache 2.0; `libshaderc.dylib` is the [build for iOS](https://github.com/khanhduytran0/shaderc) by khanhduytran0), the OpenGL headers of the Khronos Group (MIT, in `Natives/external/mesa`).

Not an official Minecraft product. Not approved by or associated with Mojang, Microsoft or Apple.
