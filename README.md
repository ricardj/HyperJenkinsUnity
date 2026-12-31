# HyperJenkinsUnity

Unity Editor extension for triggering remote Jenkins job builds directly from the Unity Inspector or the Editor toolbar menu.

## Key Components & Features

- **`HyperJenkinsUnitySO.cs`** — A `SingletonSO<HyperJenkinsUnitySO>` ScriptableObject storing your Jenkins server connection settings (`jenkinsUrl`, `jobName`, `username`, `password`) and implementing `StartBuild()`, which sends an authenticated HTTP `POST` request (`Basic` auth) to `<jenkinsUrl>/job/<jobName>/build`.
- **`HyperJenkinsUnitySOEditor.cs`** — Custom Inspector for `HyperJenkinsUnitySO` that renders a **Trigger Build** button and registers a global Editor menu command under **Tools > Start Build**.
- **`SingletonSO.cs`** — Base singleton ScriptableObject utility used to access the configured asset instance.

## Project Structure

```text
HyperJenkinsUnity/
├── Assets/
│   ├── HyperJenkinsUnity/Scripts/
│   │   ├── Editor/HyperJenkinsUnitySOEditor.cs
│   │   ├── HyperJenkinsUnitySO.cs
│   │   └── SingletonSO.cs
│   └── Scenes/SampleScene.unity
├── Packages/manifest.json
└── ProjectSettings/
```

## Tech Stack & Requirements

- **Unity:** `2021.3.19f1`
- **Language:** C# (`UnityEditor`, `UnityEngine`, `System.Net`)

## Getting Started & Usage

1. Open this repository in **Unity 2021.3.19f1** (or copy `Assets/HyperJenkinsUnity/` into an existing Unity project).
2. Create a configuration asset in the Project window via:
   `Right-Click > Create > Hyper Scriptables > New Hyper JEnkins UNity`
3. Select the created asset and configure:
   - **Jenkins Url** (e.g., `http://jenkins.example.com`)
   - **Job Name**
   - **Username** and **Password** (or Jenkins API token)
4. Trigger a build either by clicking **Trigger Build** in the asset's Inspector or by selecting **Tools > Start Build** in the Unity Editor menu bar.

> **Security Note:** Avoid committing real Jenkins credentials or API tokens in `.asset` files to version control.
