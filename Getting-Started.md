# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Unity 2021.3.31f1 for the platformer; Godot 4.5 for the WebXR source. Immersive VR also requires a compatible browser and headset.

## First useful path

1. The simplest first view is the published demo at https://haribo841.github.io/rwr/.
2. For Unity, open the Unity folder in the documented editor and play Assets/Scenes/SampleScene.unity.
3. For source inspection, import webxr-demo/project.godot in Godot. The included browser export can be served locally from docs.

Run from the cloned repository root unless a command changes directory:

~~~powershell
python -m http.server 8080 --directory docs
~~~

[Read the complete source README](https://github.com/haribo841/rwr/blob/7b90f00687d21d4e61afdd04a190a8c29371c2f5/README.md) before changing versions, configuration or input data.

## Before running anything

The repository has no packaged desktop/mobile release. Keep the source projects separate from generated browser exports and do not treat duplicate export assets as handwritten implementation code.
