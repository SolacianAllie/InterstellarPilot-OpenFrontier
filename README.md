# InterstellarPilot: Open Frontier

**InterstellarPilot: Open Frontier** is an open-source project created to continue the [InterstellarPilot](https://store.steampowered.com/app/2199580/Interstellar_Pilot_2/) Series, a beloved set of mobile games originally developed by Pixelfactor.

After being abandoned multiple times and now being removed from app stores for an extended period, the series is at risk of dying out.

This project is a **Unity 6 with URP** powered continuation of Interstellar Pilot, Originally started as just a IP2 continuation, and now a fully fledged standalone game, separate from anything IP has done in the past.

This is the **actively developed** line of the project. If your device can run it, this is the branch to use.

PLATFORM SUPPORT
------------------------------------------------------------
Support for both 32 and 64 bit systems (Excluding linux, which is stuck to 64 only)

| Platform | Format | Instructions |
|----------|--------|--------------|
| **Android** | APK | Download and install directly on your device |
| **Windows** | InterstellarPilot-OpenFrontier.exe (tar.gz) | Extract the .tar.gz file and run the executable |
| **Linux** | InterstellarPilot-OpenFrontier.x86_64 (tar.gz) | Extract the .tar.gz file and run the executable |

INSTALLATION
------------------------------------------------------------
1. **Android**: Download the APK and install via your device's app manager, OR
2. **[Obtainium](https://github.com/ImranR98/Obtainium)**: Add an app, Paste the Github URL for this project as a source, set the override source to github, then press + and install.
3. **Windows/Linux**: Download the appropriate `.tar.gz` file, extract it, and run the executable

DEVICE COMPATIBILITY
------------------------------------------------------------
Unity 6.6 sets the floor: Android devices need **OpenGL ES 3.1+ or Vulkan** (roughly 2016-era mid-range hardware and newer). Devices below that line (e.g. Adreno 3xx GPUs such as the Adreno 308) fail at startup with "Unable to initialize the Unity Engine Graphics API" - this is an engine limitation, not something the project can configure away.

**For any devices below this threshold**, we have a special version in tandem development, [OpenBackport](https://github.com/SolacianAllie/InterstellarPilot-OpenBackport).
This version runs in Unity 6.3 LTS and supports a lower floor than 6.6, however i still need people with lesser devices to notify me of issues with it.

| Requirement | This project (Unity 6.6) | OpenBackport (Unity 6.3 LTS) |
|-------------|--------------------------|--------------------------------|
| Graphics API | **OpenGL ES 3.1+** or Vulkan | **OpenGL ES 3.0+** or Vulkan |
| Android version | **8.0 Oreo (API 26)** | 7.1 Nougat (API 25) |
| 32-bit ARM (armeabi-v7a) | Supported | Supported |

Both `armeabi-v7a` and `arm64-v8a` are shipped in the APK. Google Play requires 64-bit support, and shipping both keeps 32-bit-only devices installable. The Play Store listing is filtered to compatible devices automatically.

UNITY VERSION
------------------------------------------------------------
This project targets **Unity 6000.6.4f1** with **URP 17.6.0**, and is kept on the newest Unity release deliberately so it picks up engine fixes and platform support first.

Rendering is **Forward**.

SUPPORT THIS PROJECT
------------------------------------------------------------
You can support development of this project by funding me on [Ko-Fi](https://ko-fi.com/solacianallie).
To avoid needing to monetize the game directly, Any desire from the community to support me in development of this project can be done there!
Depending on how much support i get, i will start releasing development builds of the game for people to try out and updates about things as i work on them, just to reward those who sink their own hard earned cash into helping support me while i develop this.

LICENSING & CONTRIBUTING
------------------------------------------------------------
**The source is available for review and contribution; it is not open-source software.**

This project uses a custom source-available license, provided in
[`LICENSE`](LICENSE). You may view the source and contribute changes through
the project’s approved contribution process. You may not use, redistribute,
publish, or maintain a separate fork or derivative version unless the license
expressly permits it.

The project is intended to have one maintained home: this repository.
Contributions and modifications must be submitted to this project for review
and, if accepted, incorporated here. A public GitHub fork is not permission to
develop or distribute a separate version. Please contribute through a pull
request or by being onboarded to work directly in the repository; see
[`CONTRIBUTING.md`](CONTRIBUTING.md).

The project name, logo, app icon, and other branding are not licensed for
separate use. See [`TRADEMARK_POLICY.md`](TRADEMARK_POLICY.md).

Before contributing, read [`CLA.md`](CLA.md). It explains the rights you grant
for your contributions. The CLA does not replace the project license or grant
permission to make a separate version.

Third-party code, assets, and other materials may have separate terms. Their
applicable notices and licenses must be followed.
