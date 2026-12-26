# EQA Song Window — User guide

A small, client-side song-window add-on for a **specifically modified EQ Archives server**, based on Project Quarm's song-window work. It is designed to display short-duration songs separately from regular buffs and to work with the matching server-side buff rules. It is not a general add-on for every EverQuest client.

## What it adds

| Feature | What you see or do |
| --- | --- |
| Short-duration song window | A separate window shows supported short-duration song/beneficial effects when the server enables them. |
| Duration indicators | A buff tooltip and on-icon timer show remaining duration. |
| Song window auto-hide | Use `/songs` to toggle the hide-while-empty preference. |
| Song/buff compatibility | Matching server/client changes are designed to handle the supported buff slot rules. |

The preference for auto-hiding the window is saved in the game's settings, so it does not have to be chosen every time you launch.

## Before using it

Ask the administrator of the modified EQ Archives environment whether your **exact client version**, approved add-on loader, song-window UI and server-side changes are supported. Loading this add-on into an unsupported client can crash the game or produce incorrect buff behavior.

The repository contains a checked-in build [eqa_songs.asi](Release/eqa_songs.asi), but does not supply a versioned end-user release or a documented loader install procedure. There are also older/new test files. Do not load several variants together.

**If the server administrator has provided a supported client package and installation instructions:** close the game, back up the working client/UI settings, follow that package's instructions for the specifically approved ASI version, and start the approved client. If no such instructions are available, stop there rather than experimenting with unrelated loaders or unknown executables. The repository alone is insufficient to confirm a working general installation.

## Using the window

After installation by the supported method:

1. Log into the compatible modified server and enter a zone. The server and client must agree on the supported buff/song features.
2. When a supported short effect is active, look for it in the song window. The inspected source enables six additional short-buff slots in the supported new-UI configuration.
3. Type the following in the in-game chat box to toggle auto-hide:

   ```
   /songs
   ```

4. Look for the chat confirmation. With auto-hide on, an empty song window is hidden. With it off, the window can remain visible when supported.
5. Hover over a displayed effect to check remaining duration. **Be careful clicking buff icons**, since normal clicks can remove an affected buff. Alt-click is designed to display its spell information.

### How it works (conceptual overview)

```mermaid
flowchart LR
    A["Supported client + approved add-on"] --> B["Enter zone"]
    B --> C{"Matching server support?"}
    C -->|Yes| D["Song window and approved buff rules"]
    C -->|No| E["Do not rely on add-on features"]
    D --> F["/songs toggles auto-hide"]
```

This is a functional overview, not a screenshot. There are no suitable gameplay screenshots in this repository, so the exact in-game display should be checked on the approved client.

## Troubleshooting

- **No song window:** Ask the server administrator to verify the client version, supported UI and server-side feature enablement. The window may also be hidden when there are no active supported short effects.
- **The `/songs` command has no effect:** The add-on may not be loaded or compatible. Use the server-approved procedure rather than forcing it to load.
- **Inconsistent buff behavior or game crash:** Stop using the add-on, restore the previous working client/UI setup, and inform the server administrator of the client/server version and observed behavior.
- **Uninstall:** Close the game and revert to the backed-up supported client setup following the administrator's instructions.

The [main README](README.md) identifies the project's intended environment. The current source and checked-in binary are provided for that specific development effort; this guide does not claim the binary matches the current source build or works on other servers.

*Guide reviewed against source a27b56b0; the command, saved preference, duration display and required server feature support were confirmed in source. No binary was executed and no live compatible client was available for testing.*
