DOTween Unity Package
===

## Description
Unmodified DOTween by Demigiant as a Unity package. DOTween 1.3.030 is made by Daniele Giardini, Demigiant: http://dotween.demigiant.com

The code is not changed. Only the package files around it are added. See `LICENSE`.

## How to use
Add this package to `Packages/manifest.json` and use `DG.Tweening` as usual.

## Layout
`DOTweenEditor.dll` sits in `Runtime/Editor`, next to `DOTween.dll` and `Runtime/Modules`, as in DOTween's own Asset Store folder. DOTween's editor finds its Modules folder from the editor DLL's parent folder. Unity 6 keeps packages inside the project (`Library/PackageCache`), so DOTween treats the package as a project folder and looks for `Modules` there.

## Changelog
- 1.3.31: `Editor` moved to `Runtime/Editor` so DOTween's editor finds `Runtime/Modules` (fixes "Couldn't find DOTween's Modules directory"). DOTween itself is still 1.3.030; GUIDs unchanged.
- 1.3.30: DOTween 1.3.030.
