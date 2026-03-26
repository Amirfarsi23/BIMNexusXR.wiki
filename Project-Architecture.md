# Project Architecture

## How Unity connects to BIM Nexus backend

```
Quest 2 headset (Unity app)
        ↓  HTTP requests
Flask Backend (bim-nexus)
        ↓
Neo4j + IFC files
```

The Unity app never stores building data locally.
Every piece of information comes from the Flask API at runtime.

## API calls Unity makes

| Action | API Call | Returns |
|---|---|---|
| App opens | GET /projects | List of uploaded buildings |
| User picks project | GET /get-ifc | IFC file → converted to GLB |
| User taps a wall | GET /element-info/<id> | Wall type, material, room, area |
| User speaks question | POST /chat | AI answer text → read as voice |

## Folder structure

```
BIMNexusXR/
├── Assets/
│   ├── Scenes/
│   │   └── MainScene.unity       ← main VR scene
│   ├── Scripts/
│   │   ├── APIManager.cs         ← all Flask API calls
│   │   ├── ModelLoader.cs        ← downloads + renders GLB
│   │   ├── ElementInspector.cs   ← raycast + info panel
│   │   ├── Teleporter.cs         ← controller teleportation
│   │   └── VoiceAgent.cs         ← Whisper + AI voice chat
│   ├── Prefabs/
│   │   ├── InfoPanel.prefab       ← floating VR info panel
│   │   └── TeleportMarker.prefab  ← green circle on floor
│   └── Materials/
├── Packages/
└── ProjectSettings/
```

## Technology stack

| Purpose | Tool |
|---|---|
| VR framework | Meta XR All-in-One SDK 72.0.0 |
| Controller input | Meta XR Interaction SDK |
| Load 3D model | GLTFUtility (Siccity) |
| HTTP requests | UnityWebRequest (built-in) |
| Voice input | Whisper API (OpenAI) |
| AI answers | BIM Nexus /chat endpoint (Claude) |
| Text to speech | TBD |
