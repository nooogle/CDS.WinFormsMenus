# CDS.WinFormsMenus

[![CI](https://github.com/nooogle/CDS.WinFormsMenus/actions/workflows/ci.yml/badge.svg)](https://github.com/nooogle/CDS.WinFormsMenus/actions/workflows/ci.yml)
[![CodeQL](https://github.com/nooogle/CDS.WinFormsMenus/actions/workflows/codeql.yml/badge.svg)](https://github.com/nooogle/CDS.WinFormsMenus/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/nooogle/CDS.WinFormsMenus/badge)](https://securityscorecards.dev/viewer/?uri=github.com/nooogle/CDS.WinFormsMenus)
[![NuGet](https://img.shields.io/nuget/v/CDS.WinFormsMenus)](https://www.nuget.org/packages/CDS.WinFormsMenus)
[![License](https://img.shields.io/github/license/nooogle/CDS.WinFormsMenus)](LICENSE.txt)

CDS.WinFormsMenus is a library for creating very simple and quick 
tree-view based menus on WinForms apps. It is great for simple demo and test applications, where
a conventional menu doesn't quite fit the pattern. 

It's available for .Net 8, .Net 10 and .Net Framework 4.8 applications.

It will only save you a few minutes of coding, but that leaves more 
time for the fun stuff!


## Usage

The menu consists of groups and items. Each group can contain other groups and items. Each item has an action 
associated with it.

After referencing the library, add a `CDS.WinFormsMenus.Basic.MenuTree` control to your form.

You can this create the menu like this:

```csharp
var api = menuTree.API;

var formsGroup = api.AddGroup("Forms", tooltip: "A group of items for showing colourful forms!");
formsGroup.AddItem("Red form", "Opens a red form", this, () => new RedForm());
formsGroup.AddItem("Blue form", "Opens a blue form", this, () => new BlueForm());

var actionsGroup = api.AddGroup("Actions");
actionsGroup.AddItem("Message box", "Shows a message box", ShowMessageBox);

api.ExpandAllGroups();
```

Using `menuTree.API` is recommended — it exposes only the library's own methods and properties, keeping IntelliSense focused and uncluttered by the underlying `UserControl` surface.

By default, items are activated by double-clicking or pressing Enter. You can change this to single-click by setting the `MouseActivation` property:

```csharp
menuTree.API.MouseActivation = MouseActivation.SingleClick;
```

The available values are `SingleClick` and `DoubleClick`. The Enter key always activates the selected item regardless of this setting.

![Screenshot](https://raw.githubusercontent.com/nooogle/CDS.WinFormsMenus/master/ScreenShot.png)


## Build Instructions

Follow the standard practice for building a .Net project using MinVer.
Versions are derived automatically from Git tags (e.g. `v1.2.0`). To publish a
new release, create and push a tag: `git tag -a v1.2.0 -m "Release 1.2.0" && git push origin v1.2.0`.
Between tags, MinVer appends a pre-release suffix automatically (e.g. `1.2.0-alpha.0.3`).



## License

This project is licensed under the MIT License.

## Attributions

[Hierarchy icon](https://www.flaticon.com/free-icons/hierarchy) created by Freepik - Flaticon.

