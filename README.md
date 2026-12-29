# Space Engineers Client Plugin Template

[Server/Client version of the template](https://github.com/CometWorks/server-plugin-template)

## Prerequisites

- [Space Engineers](https://store.steampowered.com/app/244850/Space_Engineers/)
- [Python 3.12](https://python.org) (requires 3.12 or newer)
- [Pulsar](https://github.com/SpaceGT/Pulsar)
- [.NET Framework 4.8.1 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net481) and
  [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## Create your plugin project

1. Click on **Use this template** (top right corner on GitHub) and follow the wizard to create your repository
2. Clone your repository to have a local working copy
3. Run `setup.py`, enter the name of your plugin project in `CapitalizedWords` format
4. Let `setup.py` auto-detect your install location or fill it in manually
5. Open the solution in Visual Studio or Rider
6. Make a test build
7. Start Pulsar with `-sources`, add the repository as a development folder with the Sources button,
   then test that the empty plugin can be enabled
8. Replace the contents of this file with the description of your plugin
9. Follow the TODO comments in the source code and implement your plugin

In case of questions please feel free to ask the SE plugin developer community on the
[Pulsar](https://discord.gg/z8ZczP2YZY) Discord server in their relevant text channels. 
They also have dedicated channels for plugin ideas, should you look for a new one.

_Good luck!_

## Remarks

### Plugin version

The plugin version lives in `Version.Build.props`, which **is** committed and imported by
`Directory.Build.props`. Keeping the version separate from the local path overrides means it
is shared by all contributors and stays under version control. Bump the version there.

### Folder path overrides

`Directory.Build.props` **is** committed and declares the overridable folder paths with empty
defaults:

- `Bin64` — the folder containing `SpaceEngineers.exe`
- `Pulsar` — the Pulsar folder the plugin is deployed into after each build, empty by default
  (see [Deployment](#deployment))

It optionally imports `Directory.Build.props.user` from the repository root, which is **not
committed** (matched by `*.user` in `.gitignore`), so each contributor keeps their own local
paths there.

To override a path manually, copy the first `PropertyGroup` of `Directory.Build.props` into
`Directory.Build.props.user`, wrapped into a top-level `<Project>` element, and fill in your
paths. `setup.py` writes that file for you with the auto-detected install location, creating
it if needed and keeping any other overrides already in it.

Leaving `Bin64` empty (or having no `Directory.Build.props.user` at all) falls back to the
auto-detection in `Directory.Build.props`, which reads the Steam registry keys on Windows and
the usual Steam locations on Linux, then resolves the game through Steam's `libraryfolders.vdf`,
so installs on a secondary Steam library are found as well. The build fails with a clear message
if `Bin64` cannot be resolved.

`Pulsar` is never auto-detected. Leaving it empty turns off deployment.

### Deployment

Builds don't deploy anything by default. Load your working copy through a Pulsar development
folder instead (start Pulsar with `-sources`, then use the Sources button), which compiles the
plugin from source when the game starts.

A deployed DLL shows up in Pulsar as a separate local plugin. If you later disable the development
folder, that stale copy can still be enabled and shadow the published version of your plugin.

To deploy anyway, set `Pulsar` in `Directory.Build.props.user`, for example to
`$(APPDATA)\Pulsar` on Windows or `$(HOME)/.config/Pulsar` on Linux, or pass it to a single build
with `dotnet build -p:Pulsar=...`. Each successful build then copies itself into Pulsar's `Local`
plugin folder:

| Build     | Deployed to                                    |
|-----------|------------------------------------------------|
| `net48`   | `<Pulsar>/Legacy/Local/<PluginName>/`          |
| `net10.0` | `<Pulsar>/Interim/Local/<PluginName>/`         |

The DLL is copied as `plugin.dll`, its symbols as `plugin.pdb` and the Pulsar Hub registration
XML from the repository root as `plugin.xml`, so Pulsar shows the plugin under its friendly name
and honours the runtime and platform restrictions declared there.

`Interim` is the Pulsar executable running Space Engineers 1 on .NET 10. It falls back to the
`Legacy` data folder when `<Pulsar>/Interim` does not exist, and so does the deployment.
(`<Pulsar>/Modern` belongs to Space Engineers 2 and is never a deployment target here.)

### Plugin configuration

You can have a nice configuration dialog with little effort in the game client.
Customize the `Config` class in the `ClientPlugin` project, just follow the examples.
It supports many different data types, including key binding. Once you have more
options than can fit on the screen the dialog will have a vertical scrollbar.

![Example config dialog](Docs/ConfigDialogExample.png "Example config dialog")

A new option may need a different default on a new deployment than on an existing one, for
example to turn a feature on only for new users. `ConfigStorage.IsNewDeployment` tells them
apart: it is `true` if the config file did not exist yet when the config was loaded, and it
keeps that value after the first save writes the file. Use it as the option's default:

```csharp
private bool newOption = ConfigStorage.IsNewDeployment;
```

A config file written before the option existed has no value for it, so the option keeps that
default, `false` in this case. A config file that exists but can't be read counts as an existing
deployment too.

### Debugging

- Always use a debug build if you want to set breakpoints and see variable values.
- A debug build defines `DEBUG`, so you can add conditional code in `#if DEBUG` blocks.
- While debugging a specific target unload the other two. It prevents the IDE to be confused.
- If breakpoints do not "stick" or do not work, then make sure that:
  - Other projects are unloaded, only the debugged one and Shared are loaded.
  - Debugger is attached to the running process.
  - You are debugging the code which is running (no code changes made since the build).

### Building and debugging on .NET 10

- Start the game with the `Interim.exe` Pulsar executable with the `-sources` command line option.
- Click on the Sources button in Pulsar's dialog, then set up a development folder for your plugin.
- Make sure to fill in the Pulsar Hub registration XML (`YourPluginName.xml` in this repo) and load that as well.
- Select `Debug` mode and run `Interim.exe`, then attach the debugger. That should allow debugging your plugin.
- Select `Release` mode to test exactly how Pulsar will build and run your plugin on the player's machine.
- The registered development folder shows up as a plugin you can select in the plugin list and save into a profile.

#### Separate .NET 10 DLL build and deployment

- Build your plugin for both `net10.0` and `net48`, which happens by default on Windows.
- Make a copy of the `Legacy` folder as `Interim`, it will have a separate set of everything
  (profiles, `Local` dir). With `Pulsar` set, the build deploys the two target frameworks side by side.
- Now you can start `Interim.exe` with debugging and debug the binary build of your plugin as usual.

### Accessing internal, protected and private members in game code

Enable the Krafs publicizer to significantly reduce the amount of reflections you need to write.

This can be done by systematically uncommenting the code sections marked with "Uncomment to enable publicizer support".
Make sure not to miss any of those. List the game assemblies you need to publicize in `GameAssembliesToPublicize.cs`.
In case of problems read about the [Krafs Publicizer](https://github.com/krafs/Publicizer) or reach out on the [Pulsar](https://discord.gg/z8ZczP2YZY) Discord server.

### AI assisted plugin development

Please consider using [CometWorks/skills](https://github.com/CometWorks/skills) for better outcomes.

### Troubleshooting

- If the IDE looks confused, then restarting it and the debugged game usually works.
- If the restart did not work, then try to delete caches used by your IDE and restart.
- If your build cannot deploy (just runs in a loop), then something locks the DLL file.
- Look for running game processes (maybe stuck running in the background) and kill them.

### Release

- Always make your final release from a RELEASE build. (More optimized, removes debug code.)
- Always test your RELEASE build before publishing. Sometimes it behaves differently.
- In case of client plugins the Pulsar compiles your code, watch out for differences.

### Communication

- In your documentation always include how players or server admins should report bugs.
- Try to be reachable and respond on a timely manner over your communication channels.
- Be open for constructive critics.

### Abandoning your project

- Always consider finding a new maintainer, ask around at least once.
- If you ever abandon the project, then make it clear on its GitHub page.
- Abandoned projects should be made hidden on Pulsar Hub.
- Keep the code available on GitHub, so it can be forked and continued by others.
