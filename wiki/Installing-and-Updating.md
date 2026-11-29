# Installing and updating

[← Wiki home](README.md)

## Installing

1. Go to the Da-Maps [Releases](https://github.com/Kaesken/Da-Maps/releases) page.
2. Under the newest release, download **`DaMaps-Editor-Setup-<version>.exe`**.
3. Run it. It installs for your Windows user only, so it doesn't ask for administrator rights.
4. Start **DaMaps Editor** from the Start menu or the desktop shortcut.

### "Windows protected your PC"

The editor isn't code signed (signing certificates cost money every year), so Windows SmartScreen may warn that it doesn't recognise the program. That's expected. Click **More info**, then **Run anyway**. You only see this the first time.

### Where things are installed

| What | Where |
|---|---|
| The program | `%LOCALAPPDATA%\Programs\DaMaps Editor` |
| **Your maps** | `Documents\DaMaps` |
| Pictures you make | an `art` folder inside your maps folder |

The program and your maps are kept apart on purpose: installing, updating and uninstalling replace the program folder, and never touch `Documents\DaMaps`. **File → Show saved maps folder** opens it for you.

## Updating

The editor keeps itself up to date.

- **On its own:** a few seconds after it opens, the editor quietly checks GitHub for a newer version. If it finds one, it asks.
- **Whenever you like:** **Help → Check for updates…**. If you're up to date, it says so.

When an update is available you'll see what's new and two buttons, **Update now** and **Later**. **Update now**:

1. downloads the update (most are a few hundred KB),
2. closes the editor, asking first if you have unsaved changes,
3. installs it, and
4. opens the editor again, usually within a few seconds.

Now and then an update needs the **full installer** (a new version of the program's engine, for example). The editor downloads and runs it for you, silently, and still reopens itself afterwards. It just takes a little longer.

> **Tip:** if an update ever seems stuck (it closes, reopens on the old version, and offers the same update again), close any other program that might have the editor's files open, then try again. See [Troubleshooting](Troubleshooting.md#an-update-keeps-coming-back).

**Help → About DaMaps Editor** shows which version you have.

## Uninstalling

Either:

- **Start menu → Uninstall DaMaps Editor** (search for it if you don't see it), or
- **Windows Settings → Apps → Installed apps → DaMaps Editor → Uninstall**.

Your maps in `Documents\DaMaps` stay where they are. Delete that folder yourself if you want them gone too.
