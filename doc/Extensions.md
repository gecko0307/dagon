# Extensions

Some functionality in Dagon is implemented via extension mechanism. Extensions are [DUB sub-packages](https://dub.pm/dub-reference/subpackages/) and should be explicitly added as dependencies to your project, for example:

`dub add dagon:newton` - adds Newton extension available as `dagon.ext.newton` package import.

All extensions are experimental and not guaranteed to work on all operating systems. Most of them require shipping third-party libraries with your application.

Available extensions:

* `dagon:assimp` - [Assimp](https://github.com/assimp/assimp) library integration
* `dagon:exformats` - additional image formats support (WebP, AVIF, TIFF)
* `dagon:imgui` - immediate mode GUI extension that uses [Dear ImGui](https://github.com/ocornut/imgui) via [i2d-imgui](https://github.com/Inochi2D/i2d-imgui) dynamic binding
* `dagon:iqm` - [IQM](http://sauerbraten.org/iqm/) model format loader and renderer (deprecated, use `dagon.resource.iqm` instead)
* `dagon:ktx` - [KTX/KTX2](https://www.khronos.org/ktx/) textures support
* `dagon:jolt` - rigid body physics simulation extension that uses [Jolt Physics](https://github.com/jrouwe/joltphysics) via [joltc](https://github.com/amerkoleci/joltc) wrapper
* `dagon:newton` - rigid body physics simulation extension that uses [Newton Dynamics](https://newtondynamics.com/forum/newton.php) library via [bindbc-newton](https://github.com/gecko0307/bindbc-newton) dynamic binding
* `dagon:nuklear` - immediate mode GUI extension that uses [Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) library via [bindbc-nuklear](https://github.com/Timu5/bindbc-nuklear) dynamic binding (deprecated, `dagon:imgui` recommended instead)
* `dagon:openxr` - [OpenXR](https://www.khronos.org/openxr/) integration
* `dagon:openvr` - [OpenVR](https://github.com/ValveSoftware/openvr) integration
* `dagon:physfs` - [PhysFS](https://github.com/icculus/physfs) integration
* `dagon:audio` - [SoLoud](https://github.com/jarikomppa/soloud) integration
* `dagon:video` - [libVLC](https://www.videolan.org/vlc/libvlc.html) integration
* `dagon:network` - UDP client on top of [ENet](http://enet.bespin.org/)
* `dagon:server` - UDP server framework. Uses the same mechanism as `dagon:network`
* `dagon:security` - secure transport protocol (STP) for client-server online games.
