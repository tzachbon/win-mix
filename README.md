# Win Mix

Win Mix is a native Windows tray mixer for SteelSeries Sonar Gaming, Chat and Media outputs, plus a selected headset master output. It runs on Windows 10 version 2004 or newer, x64.

Download the per-user installer from the [latest release](https://github.com/tzachbon/win-mix/releases/latest). Releases include a SHA-256 checksum. The installer includes the application runtimes and does not require developer tools. Uninstall from Windows Settings > Apps > Installed apps.

**Start with Windows** is enabled on first installation. Win Mix starts in the tray by default. Turn on **Open mixer on startup** in Settings to show the mixer when you sign in. Updates preserve both choices.

![Win Mix mixer window showing Game, Chat, Media, headset master, and the app sessions panel.](docs/images/mixer.png)

*Installed Win Mix 1.0.1 on Windows 11.*

## Controls

Hold **Left Ctrl + Left Alt** to show quick controls at the bottom center of the current monitor. The row is **Main, Game, Chat, Media**. Main controls the headset master output selected in Settings. Hover a channel or use Left/Right to select it; scroll or use Up/Down to change its volume by two percentage points; press M to toggle mute. Release either modifier or press Escape to hide the controls. Release both keys before starting another gesture.

In **Settings > Keyboard shortcuts**, record a replacement opening shortcut or mute key. Release all recorded keys, then choose **Apply** to save and activate both bindings. **Cancel** discards edits. **Restore defaults** stages Left Ctrl + Left Alt and M until you apply them. Mute is one additional key pressed while the opening shortcut is held. The hints and tray tooltip follow the active bindings.

Opening shortcuts can be a single key or a simultaneous combination, including modifier-only combinations. Arrow keys and Escape stay reserved, and the opening shortcut cannot contain the selected mute key. Single-key shortcuts show a warning because they replace that key's normal action. Mix consumes the key that completes a shortcut and its repeat/release events. Earlier keys in a combination may already have reached the foreground application. Windows-reserved shortcuts such as Ctrl+Alt+Delete and Win+L are unsupported. Conflicts with other shortcut tools and hardware key rollover are not automatically detected.

The tray menu opens Mixer, Settings, or exits. Closing Mixer keeps Win Mix in the tray. Settings lets you choose a Windows output for each channel and the headset master, control the startup option, and change keyboard shortcuts. If Windows changes the ID of a recognized Sonar or Arctis output, Win Mix reconnects it when exactly one matching output is active. Other missing saved devices remain unavailable until they return or you choose another one. An already-missing device saved by an older version may need one manual selection.

In **Settings > App channels**, choose **Game**, **Chat**, or **Media** beside an app to move its Windows audio output. **Add app...** lets you choose an `.exe` before it runs. Configured apps without an audio session appear under **Not running**. Adding a file alone makes no routing change; choose a channel to save its assignment. Assignments apply when an app next plays audio and wait if the channel's output is unavailable. The status shows the output Windows currently reports, separately from the saved choice.

Assignments apply to the executable, including its supported processes and sessions. Apps with an explicit in-app output may need that setting changed to Default or playback restarted. System sounds and sessions without a verifiable single-process executable cannot be routed. Routing uses a private Windows interface; a Windows update may make an assignment fail, which Settings reports. Win Mix must be running to apply a changed offline assignment. Previously applied Windows output preferences can remain after Win Mix exits.

Win Mix controls Windows endpoint levels and active app-session levels. It does not integrate with a headset dial, ensure game-specific overlay compatibility, or synchronize Sonar's internal mixer. Levels come from Windows; muting preserves volume, and changing volume preserves mute. Settings store endpoint IDs, whether a recognized output may reconnect automatically, app executable/channel assignments, keyboard shortcuts, and the selected quick-control channel, not audio levels. App routing changes playback output only, preserving endpoint levels, mute, and global Windows defaults.

This build is unsigned, so Windows may show a reputation warning.

## Updates

In Settings, **Check for updates** checks the latest stable GitHub release only when clicked. **Update to…** downloads and verifies the installer, shows installation progress, then reopens Settings with the new version. Downloads can be canceled. Settings and startup preferences are preserved. Development builds link to the release page instead of installing. Version 1.0.1 needs one normal installer upgrade to gain this button.

Updates use GitHub HTTPS release metadata, SHA-256, size and file-version checks. Installers remain unsigned. There are no automatic checks or background downloads. Failed downloads never launch; if the installer itself fails after closing Win Mix, use its error message and reopen the app or rerun the installer.

## Code signing policy

Windows code signing is **pending**. The project is applying for free code signing from SignPath Foundation, and current installers are still unsigned. When signing starts, Windows releases will say:

Free code signing provided by [SignPath.io](https://about.signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

- Authors and committers: [tzachbon](https://github.com/tzachbon)
- Reviewers: [tzachbon](https://github.com/tzachbon)
- Approvers: [tzachbon](https://github.com/tzachbon)

Only Win Mix's own executables and its installer will be signed, from GitHub Actions builds of this repository, and every release needs a manual approval.

See the [privacy policy](PRIVACY.md) for what Win Mix and the bundled Windows App SDK send over the network.

## Support

Use the [GitHub issue templates](https://github.com/tzachbon/win-mix/issues/new/choose) for ordinary bug reports and feature requests. Do not post credentials, device IDs, personal paths, or unredacted diagnostics. Report suspected vulnerabilities privately using the instructions in [SECURITY.md](SECURITY.md).

For local settings and error-file locations and redaction guidance, see [Diagnostics](CONTRIBUTING.md#diagnostics).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for the pinned SDK, checks, installer prerequisites, source map, and audio-probe safety. The project is distributed under the [GNU GPL v3.0](LICENSE) (`GPL-3.0-only`); third-party notices are in [Licenses](Licenses/).

## Release

See [contributing and releasing](docs/releases.md) for PR title rules, versioning, the paused release pipeline, and recovery. `VERSION` is the application and installer version source.
