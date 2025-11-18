# Dreadhalls (Unity project)

Short Unity project snapshot and quick start instructions.

## Project overview

This repository is a Unity project (folder: `dreadhalls`) containing scenes, assets, and scripts for a first-person/horror-style game prototype. The workspace includes two main scenes in `Assets/Scenes`: `Title.unity` and `Play.unity`.

## Unity Editor

- Recommended Unity Editor: 2018.4.28f1 (project ProjectSettings indicates this editor version).
- This project uses built-in and package-managed modules; notable packages present in `Packages/manifest.json` include:
  - com.unity.textmeshpro
  - com.unity.ads
  - com.unity.analytics
  - com.unity.purchasing
  - com.unity.package-manager-ui

If you open the project with a different Unity version, Unity will prompt to upgrade or reimport assets. For best results use the same 2018.4 LTS version or a compatible 2018.x release.

## Quick start — open and play

1. Open Unity Hub (or the Unity Editor) and add/open the project folder `dreadhalls`.
2. In the Project window, go to `Assets/Scenes` and open `Title.unity` (or `Play.unity`).
3. Press the Play button in the Unity Editor to run the currently open scene.

Notes:
- To test the game flow from the player start, open `Play.unity`.
- If the scene doesn't play as expected, check the Console for missing references or script compilation errors.

## Notable files & folders

- `Assets/Scenes/Title.unity` — Title/menu scene.
- `Assets/Scenes/Play.unity` — Main gameplay scene.
- `Assets/DontDestroy.cs` — likely keeps objects across scene loads (persistent manager).
- `Assets/LoadSceneOnInput.cs` — helper to change scenes on input events.
- `Assets/GrabPickups.cs` / `Assets/Pickup.cs` — scripts that implement item pickup/grab behavior.
- `Assets/Prefabs/` — prefabs used by the scenes (floor/wall blocks, pickup prefabs).

If you plan to extend or debug gameplay, start by opening these scripts in your IDE (Visual Studio / Rider) and inspect the MonoBehaviour entry points (Start, Update, OnTriggerEnter, etc.).

## Building the project

1. Open `File > Build Settings...` in the Unity Editor.
2. Add the scenes you want to include (Title and/or Play) to the Scenes In Build list.
3. Choose your target platform (Standalone Windows, Android, etc.) and configure Player Settings.
4. Click Build (or Build And Run).

Tips:
- For a clean build or if you see strange compilation/import problems, try closing Unity and deleting the `Library/` folder (Unity will reimport on next open). This can take a while.

## Troubleshooting

- Compilation errors: open the Console window and fix the first error — many later errors are cascade effects.
- Missing packages: open `Window > Package Manager` and install any missing listed packages (TextMeshPro is commonly required).
- Editor version mismatch: use Unity Hub to install the matching 2018.4.28f1 editor if possible.

## Contributing

Contributions are welcome. A few guidelines:
- Open issues describing bugs or feature requests.
- Create feature branches and open PRs with a clear description of the change.

## License

This repository does not include a license file. Add a `LICENSE` file at the project root if you intend to make the project public with specific licensing terms.

## Credits / Notes

- Project root solution file: `dreadhalls.sln` (contains Unity assemblies for IDE integration).
- This README was generated from the repository contents (scenes, scripts and ProjectSettings). For deeper context, inspect the `Assets/` folder and the project settings.
