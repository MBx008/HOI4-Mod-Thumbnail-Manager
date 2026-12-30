# HOI4 Mod Thumbnail Manager

## Important
- The application modifies the launcher database.
- Close the Paradox Launcher before applying changes.
- NOTE: The thumbnail changer does NOT work for mods downloaded via Steam workshop or Paradox launcher
- The selected image must be inside the mod folder.
- The app adds or updates `picture=` in `descriptor.mod` only when needed.
- A temporary backup is created before modification.
- Keep the database backup until you have confirmed the thumbnail works.

## Requirements
- Hearts of Iron IV
- Paradox Launcher
- Windows
- Access to the HOI4 mod directory

## Step by step
1. Mod selection: Select your mod's .mod file.
2. [OPTIONAL] If your .mod does not have a picture="example" defined you will have to give a thumbnail filename, format, and location (in the mod folder).
3. [OPTIONAL] The app will automatically try to select the `launcher-v2.sqlite`. In case it fails to do so the user has to select it manually. 
   The file should be under `Documents\Paradox Interactive\Hearts of Iron IV\launcher-v2.sqlite`
4. Once everything is set up the `Apply thumbnail` button will become available. Once you press it a temporary backup file will be generated in case the app has unexpected issues.

## Workflow
1. Select the external `.mod` file from the HOI4 `mod` directory.
2. Resolve the mod folder from its `path=` entry (or the matching sibling folder).
3. Read the mod's `descriptor.mod` and locate its `picture=` entry.
4. If `picture=` points to an existing PNG/JPG/JPEG, use it. If no `picture=` entry exists, ask for a filename (default `thumbnail`) and format, then locate the image if necessary.
5. Find the matching `source='local'` row in `launcher-v2.sqlite` by `dirPath`.
6. When applying, back up the database, update `thumbnailPath`, verify the saved value, and report the backup location.
