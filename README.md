# Carrom Using Mirror

A Unity project for a carrom game using the Mirror networking framework.

## Project details

- **Engine:** Unity 2020.2.0f1
- **Language:** C#
- **Networking:** Mirror
- **Packages:** Unity UI/TextMeshPro and the project dependencies listed in `Packages/manifest.json`.

## Open the project

1. Install Unity **2020.2.0f1** using Unity Hub.
2. Clone or download this repository.
3. Add the repository folder in Unity Hub and open it with the specified Editor version.
4. Wait for package resolution and asset import to finish.
5. Open the relevant game scene from the Project window and press **Play**.

## Repository layout

- `Assets/` — game scenes, scripts, prefabs and visual assets.
- `Packages/manifest.json` — Unity and networking package dependencies.
- `ProjectSettings/` — Unity project settings.

## Networking

Mirror is included in the project. The exact transport, room/lobby flow, authority model and connection configuration should be verified in the scene and network manager before deployment. Test with multiple local game instances and the intended transport before treating multiplayer as release-ready.

## Development notes

- Keep Unity's `.meta` files alongside their corresponding assets.
- Do not remove or modify vendored Mirror files without checking package ownership and update strategy.
- Generated Unity folders and local IDE files are excluded by `.gitignore`.

Controls, supported platforms, server hosting requirements and screenshots can be added after a verified gameplay pass.
