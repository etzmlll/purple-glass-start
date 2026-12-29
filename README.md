# Purple Glass Start

A single Windhawk switch for the Windows 11 Start menu and taskbar. Both surfaces use a violet tint with light background blur. Pinned apps have rounded tiles with separate hover and pressed states.

## Design previews

![Start menu with violet glass tiles](start-preview.png)

![Violet glass taskbar](taskbar-preview.png)

## Install from source

1. Download [purple-glass-start.wh.cpp](purple-glass-start.wh.cpp) using the raw file button. Review the source before compiling it.
2. In [Windhawk](https://windhawk.net/), disable Windows 11 Start Menu Styler and Windows 11 Taskbar Styler if installed. Running both sets of styles can cause conflicts.
3. Choose **Create a New Mod**, replace the template with the entire source file, then select **Compile Mod** and enable it.
4. To undo the change, disable Purple Glass Start and re-enable your previous stylers if desired.

## Compatibility

Tested for loading on Windows 11 25H2 x64 with Windhawk 1.7.3. Layout and transparency may vary with Windows updates, screen scaling and accessibility preferences. The tile size is fixed. The mod does not change pinned apps, hide recommended items or remove the All apps list. Those are separate Windows settings.

## Credits and license

This independent community build combines [Windows 11 Start Menu Styler 1.8](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/windows-11-start-menu-styler.wh.cpp) and [Windows 11 Taskbar Styler 1.11.2](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/windows-11-taskbar-styler.wh.cpp) by m417z and contributors.

Changes made in December 2026 include a shared switch, separate settings for each surface, a violet glass preset and pinned tile styling. Published under [GNU GPL version 3](LICENSE). This repository is independent of the official Windhawk catalog.
