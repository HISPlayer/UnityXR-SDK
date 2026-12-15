# AI Skills

The HISPlayer Unity XR SDK package includes **AI skills**: files that help an AI coding assistant work with HISPlayer SDK 6.4.0-xr in a Unity 6 project for Meta Quest, PICO and Android XR headsets (for example Samsung Galaxy XR).

A skill is a Markdown document with the steps for one task, the API names that the task uses, common problems and checks. The package also has reference files and C# templates that the skills use.

The AI skills are **optional**. Playback, compilation and the editor tools of the SDK do not need them, and you can delete the folder.

## Where the files are

In a project that has the SDK package, the folder is usually:

```
Packages/com.hisplayer.hisplayersdk/AI/
```

| Folder | Content |
|---|---|
| `Skills/` | One folder for each task. Each folder has a `SKILL.md` file. |
| `References/` | The facts that the skills use: API names, features, project settings, packages, supported headsets, and problems with their fixes. Keep this folder together with `Skills/`. |
| `Templates/` | C# files that the skills copy into your project. The files end in `.txt` so that Unity does not compile them in the package. Remove the `.txt` when you copy a file. |

`README.md` in the same folder has the SDK version and the skills version.

## How to use the skills

Importing the SDK does not register the skills with your assistant. Use them in one of these ways:

1. **Name the file.** Ask the assistant to read the skill before it works. Use the full path from the project root:

   > Read Packages/com.hisplayer.hisplayersdk/AI/Skills/hisplayer-xr-add-player/SKILL.md, then add a 360° video player to my scene.

2. **Register the folders.** Some assistants can find skills in their own skill folders. Follow the instructions of your assistant to add the folders in `Skills/`. Keep `References/` and `Templates/` in the same place as `Skills/`: the skills point to them with relative paths.

3. **Give the content.** If the assistant cannot read local files, attach the `SKILL.md` file and the reference files that it names, or paste their text.

If you are not sure which skill to use, start with `hisplayer-xr-setup`.

When you ask, say what you know: the headset, the Unity version, the path of the SDK package and the Android package name. **Do not write your license key in a prompt, and do not let the assistant write it into a file.** Type it yourself in the Inspector of the HISPlayer component.

## Skills

| Skill | Use it to |
|---|---|
| `hisplayer-xr-setup` | Set up a Unity 6 project for HISPlayer SDK 6.4.0-xr: import the SDK, install the XR packages, and apply the XR Plug-in Management, OpenXR and Android Player Settings. |
| `hisplayer-xr-add-player` | Add a HISPlayer XR video player to a scene without the samples: a `HISPlayerManager` subclass with ExternalSurface XR layers (flat, 360°, 180°, stereo), the scene objects and the Inspector values. |
| `hisplayer-xr-features` | Add or understand a feature: Widevine DRM (L1/L3), 360°/180° and stereoscopic or MV-HEVC video, multistream, showing one video twice (surface copy), offline download, external subtitles, spatial audio, ambisonic audio, adaptive bitrate, custom HTTP headers, local files and logs. |
| `hisplayer-xr-build` | Build an Android APK in batch mode, install it on a headset with adb, and read the device log. |
| `hisplayer-xr-new-app` | Create a new Unity 6 XR video app from the HISPlayer OpenXR sample (Meta Quest, PICO) or the Android XR sample (Galaxy XR), and build an APK. |
| `hisplayer-xr-troubleshooting` | Find the cause of a problem: black or missing video layer, license errors, wrong colors, stereo or 360° problems, crashes on scene change, DRM failures, offline playback, compile, Gradle and adb errors. |

## Example requests

Ask your assistant to read the relevant skill, then give it a concrete task such as:

- "Use hisplayer-xr-setup to set up this project for a Meta Quest 3, and show me the plan before you change anything."
- "Use hisplayer-xr-add-player to add a 360° video player that plays an HLS stream."
- "Use hisplayer-xr-features to add Widevine DRM to my player script."
- "Use hisplayer-xr-features to show the same video on a wall in the room as well."
- "Use hisplayer-xr-build to build an APK of this project, and ask me before you install it on the headset."
- "Use hisplayer-xr-new-app to make a new Quest app from the HISPlayer OpenXR sample."
- "Use hisplayer-xr-troubleshooting to find out why the video plays but the picture is upside down on the headset."

If the assistant does not find the skill by its name, give the full path, as in [How to use the skills](#how-to-use-the-skills). For troubleshooting, include the relevant Console or device log messages, the headset, and whether the problem occurs in the Unity Editor, on the headset, or both. Never put your license key in a request.

## What the skills can and cannot do

- The skills are **instructions, facts and code templates**. They do not run by themselves. An assistant that can run commands can follow the steps for setup and build (Unity batch mode, adb). An assistant that cannot run commands can explain the steps and write code, and you run the commands yourself.
- The skills tell the assistant to ask before it changes app-wide settings, downloads a file or installs an app on a headset. The assistant decides whether it follows this.
- A skill that describes a feature does not enable it on an unsupported headset, platform or configuration.
- Facts that were found on a device carry a tag such as `[device: Quest 3, 2026-12]`: the headset and the date of the test. Check them again when your headset, system version or Unity version is different.
- The skills were written and tested with Claude Code. They are plain Markdown files, but we have not tested them with other assistants. They may be followed less well.

If a suggestion of an assistant does not agree with the SDK API or with this documentation, trust this documentation. Test in the Unity Editor and on the headset.

## Versions and updates

Each `SKILL.md` has this information at its top:

| Field | Meaning |
|---|---|
| `sdk-version` | The SDK version that the skill was written for. |
| `skill-version` | The version of the skills. |
| `verified` | The date of the last check against the SDK. |

Use the skills that came with your installed SDK package. When you update the SDK ([Update the SDK](/update-the-sdk.md)), update the `AI/` folder too, and replace any copy that you made in another place.
