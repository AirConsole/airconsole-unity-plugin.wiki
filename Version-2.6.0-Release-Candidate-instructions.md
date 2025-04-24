Thank you, if you are participating in testing and finalizing the AirConsole Unity Plugin 2.6.0.
Following are instructions as of 2.6.0 RC1.


# 1. Setting up in a new project

In this case, the only thing you need to do is download [airconsole-unity-plugin-v2.6.0-rc1.unitypackage](https://github.com/AirConsole/airconsole-unity-plugin/blob/marc-improve-plugin-for-upgrades/Builds/airconsole-unity-plugin-v2.6.0-rc1.unitypackage?raw=true) and import it (see 1.1). Afterwards please follow the normal instructions.


## 1.1 Importing the release candidate package

Importing the AirConsole 2.6.0 RC1 unitypackage:

1. Open `Assets > Import Package > Custom Package...`
2. Select `airconsole-unity-plugin-v2.6.0-rc1.unitypackage` in your downloads directory


# 2 Upgrading from AirConsole Plugin 2.5.x

## 2.1 Upgrading to 2.6.0 RC1

We aim to automate all steps before the final release but for now please execute the following steps:

1. Delete the Assets/AirConsole directory completely.
2. If you don't need them, remove from `Plugins/Android` the following files: AndroidManifest.xml, all gradle files.
3. Import the RC1 package as described under `1.1 Importing the release candidate package`



# 3 Upgrading from older AirConsole plugin versions

Please first follow [Updating the Unity Plugin to a newer version](https://github.com/AirConsole/airconsole-unity-plugin/wiki/Upgrading-the-Unity-Plugin-to-a-newer-version)