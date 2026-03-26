# Step 2 — Building Loads in Headset

**Status: 📋 In Progress**

## Goal

User puts on Quest 2 → opens BIM Nexus app → building model appears in 3D space at 1:1 scale.

## Plan

1. Install GLTFUtility package — loads .glb files at runtime
2. Create APIManager.cs — calls Flask /get-ifc endpoint
3. Add /get-model-glb endpoint to Flask backend — converts IFC → GLB
4. Create ModelLoader.cs — downloads GLB → renders in scene
5. Build APK → deploy to Quest 2 → test

## Technical notes

Unity cannot parse IFC files natively — the Flask backend converts IFC to GLB format first.
GLTFUtility then loads the GLB into the Unity scene at runtime.

## Status

🔄 Coming next
