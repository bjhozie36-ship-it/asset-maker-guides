# Godot asset pack has broken paths after install

Your pack works in your project. A buyer drops it into theirs, and scenes open with missing textures or fail to load. Here is why, and how to test before you release.

## Why it happens

Godot scenes and resources point at other files by path. The [File system page of the Godot manual](https://docs.godotengine.org/en/stable/tutorials/scripting/filesystem.html) says "The path res:// will always point at the project root".

- **The folder changes:** you built the pack at one path, and the buyer puts it at another. The references still name the old path. The manual warns: "Never move assets from outside Godot, or dependencies will have to be fixed manually."
- **The case changes:** the same page says "under Windows and macOS, file and path names are case insensitive". A reference that works there can fail on other platforms, such as Linux or Android.
- **A file was never copied:** something in your project, outside the pack folder, is still referenced.

## Fix 1, free: test the install yourself

1. Create a new, empty Godot project.
2. Copy the pack in exactly as a buyer would, to the folder you will tell buyers to use.
3. Open every scene in the pack. Note anything that is missing or fails to load.
4. If you can, repeat the test on Linux to catch case problems.

This is the test that matters, and it is free. It takes time for a large pack, and you repeat it for every release.

## Fix 2, free: make the paths harder to break

- Build the pack in the same folder you tell buyers to install it in, and state that folder in your readme.
- Move and rename files only inside Godot. The manual says to "do all your move, delete and rename operations from within Godot, on the FileSystem dock."
- Use lowercase names. The manual calls this "One fool-proof convention".

## Fix 3, paid: check the paths before the test install

I make [Godot Pack Install Check](https://bhoz4.itch.io/godot-pack-install-check?utm_source=github&utm_medium=guide&utm_campaign=godot-asset-pack-broken-paths-after-install) ($12, with a free interactive demo that runs a built-in sample). You choose the pack folder, its original res:// path and the path you intend buyers to install it at. It flags stale absolute paths, case mismatches and missing files, and exports a CSV of findings for your release checklist. You unzip it and open index.html in desktop Chrome. The download includes a worked sample and a quick-start guide.

> It checks standard external resource declarations in Godot 4 text scenes and resources. Its output is a list of findings, so you still make the fixes, and you should confirm the results in the destination project with Fix 1.

## Which one to use

- Every pack, every release: Fix 1 and Fix 2.
- A pack with many text scenes and resources, where opening each one is slow: run Fix 3 first, fix what it lists, then do Fix 1.

---

Written by the maker of Godot Pack Install Check. The tool was built with an AI coding assistant. Godot Engine is the work of its contributors; this site is not affiliated with the Godot project.
