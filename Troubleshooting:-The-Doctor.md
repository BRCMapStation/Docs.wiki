# Troubleshooting

## The Doctor

MapStation includes a tool to scan your map for potential problems.

> :warning:**NOTE:** the Doctor cannot find _all_ problems. Future updates to MapStation may improve the Doctor's scanning.

In MapStation.Editor, access the Doctor from the "BRC MapStation" menu:

![image](https://github.com/BRCMapStation/Docs/assets/376504/cbff1508-ccd3-48e0-83dd-d6c4184c45ef)

Click "Analyze" to scan the currently opened map.

![image](https://github.com/BRCMapStation/Docs/assets/376504/fbe25793-3fbe-4233-80fb-dd0ef97f5745)

The Doctor reports two types of problems:

<table>
<tr><td>Errors</td><td>these are likely to crash the game</td></tr>
<tr><td>Warnings</td><td>these are less fatal and might not crash, but they should usually be fixed</td></tr>
</table>

In the example above, the Doctor has found 2 warnings and 1 error.  The error, a missing Sun, will crash the game if you try to load this map. It is necessary to add a Sun. After fixing a problem, you can click "Analyze" again to confirm it is fixed.

## The Doctor in-game

The Doctor is also available in-game.

> :warning:**NOTE:** An in-game Doctor scan may produce slightly different results than the editor, because some problems can _only_ be detected in-game or in-editor.

In-game Doctor is accessed from our Debug UI. If necessary, press F6 to disable keyboard and mouse controls and show your mouse cursor.
Click "Map Doctor," then "Analyze."

![image](https://github.com/BRCMapStation/Docs/assets/376504/4c0cd592-3eaf-4597-908f-bb163c6a2b1d)

In this example, we have fixed the missing Sun and Graffiti UID problems identified by the Doctor in-editor, but we still have a broken teleporter.

![image](https://github.com/BRCMapStation/Docs/assets/376504/3795d362-dc40-48e4-bc7a-2aa6ea44fe61)

If you also have the [Unity Explorer](https://github.com/sinai-dev/UnityExplorer) mod installed, you will see a button to open the offending object in Unity Explorer.

![image](https://github.com/BRCMapStation/Docs/assets/376504/873556fb-0a8c-44b3-93a8-796164f30e40)
