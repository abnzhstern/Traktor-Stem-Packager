TRAKTOR STEM PACKAGER 1.0.4 — MAC INSTALLATION

This build is not Apple-notarized. Installation may require one brief Terminal step, depending on your Mac's security settings. Terminal is not needed for normal use after installation.

WHAT THIS APP IS

Traktor Stem Packager does not create or separate stems. It packages four stems you already created or received from a producer, composer, label, or stem-separation service, together with the matching stereo master.

CHOOSE ONE OF TWO WORKFLOWS

1. AAC Stem File creates one simple, shareable 320 kbps AAC .stem.mp4.
2. Lossless Linked Stems preserves the source PCM and links the stems to the existing Traktor master entry.

In the app, orange always marks the one action to take next. Blue explains the current step, green means ready or complete, and red identifies a problem that must be corrected.

Audio pickers remember the last folder used. In Preferences, Starting Audio Folder can instead be set to a fixed project or music folder.

AAC STEM FILE WORKFLOW

The AAC workflow creates one shareable .stem.mp4 file. Drag that finished .stem.mp4 directly into Traktor's Track Collection or a deck; the four packaged stems will be present automatically. No master-track analysis or linked-folder setup is required for this workflow. Traktor treats the finished .stem.mp4 as a new track, so cues, beat grids, loops, and play history from a separate stereo-master entry do not transfer automatically.

Files can be added individually, or Import Folder can propose assignments from a folder containing exactly five supported audio files. Always review the proposed assignments before accepting them. Drag a file onto another slot to reassign it. Accepted assignments lock; choose Edit Assignments to change them. After either manual entry or folder import is accepted and verified, the orange primary action becomes available. Start New Package (Command-N) resets the current package without deleting source files or changing saved workflow and folder preferences.

IMPORTANT
Keep these two items together in this folder:
• Install Traktor Stem Packager.command
• Traktor Stem Packager.app

METHOD 1 — TRY THIS FIRST

1. Control-click or right-click “Install Traktor Stem Packager.command.”
2. Choose Open.
3. If macOS asks whether you are sure, choose Open again.
4. The installer will place the app in Applications and launch it.

If macOS says Terminal needs permission to modify apps, choose Allow. That permission is used only to place or replace Traktor Stem Packager in the Applications folder.

If an older version is already installed, you do not need to delete it first. The installer closes it, installs the new version in the same Applications location, and moves the previous copy to the Trash as a recoverable backup.

METHOD 2 — IF MACOS SAYS THE COMMAND CANNOT BE OPENED

1. Open Terminal from Applications > Utilities.
2. Type: zsh followed by one space. Do not press Return yet.
3. Drag “Install Traktor Stem Packager.command” from this folder into the Terminal window.
4. Press Return.
5. Wait for the message that Traktor Stem Packager was installed successfully.

The completed Terminal line will look similar to this:

zsh "/Users/yourname/Downloads/Traktor Stem Packager Installer/Install Traktor Stem Packager.command"

WHAT THE INSTALLER DOES

• Places Traktor Stem Packager.app in Applications.
• Clears quarantine attributes from this app only.
• Repairs executable permissions.
• Creates and verifies a local ad-hoc signature.
• Launches the installed app.
• Moves an older installed copy to the Trash as a recoverable backup.

Updates use the same app name and Applications location. The app does not install audio files, engines, or large support folders elsewhere on your Mac. Normal macOS preference data may remain between versions.

The installer does not disable Gatekeeper or change system-wide Mac security settings.

Because this free build is not signed and notarized through Apple's Developer Program, macOS behavior may vary by version or security software. If installation fails, copy the complete Terminal error message when asking for help.

LOSSLESS TRAKTOR HANDOFF

The lossless workflow checks Traktor's collection first. If the exact master file at that saved location is already analyzed, the import step is skipped. The stems are linked to the existing collection entry without replacing the master or removing its cues, beat grid, loops, or other Traktor data.

If the master is already analyzed in Traktor, add that exact same master file and the four matching stems to the app. The app links the four lossless stems to the existing track and preserves its Traktor data.

If the master is not in Traktor, add the master and four stems to the app. The app walks you through importing and analyzing the master, then links the four lossless stems to it as a new track.

Traktor saves additions and deletions to collection.nml when it closes. If Traktor is open, the app treats the on-disk collection as potentially out of date. Before every lossless installation, the app closes Traktor when necessary and rechecks the newly saved collection. It will not install anything unless the selected master is still present and analyzed. If the master is missing, the app highlights it in Finder and tells you to import it into Traktor's Track Collection.

While the app is open, it monitors the saved collection and Stems folder and updates when Traktor writes changes. The Traktor Status line says SAVED STATE while Traktor is open because very recent changes may still exist only inside Traktor. Choose Refresh Traktor Status at any time; closing Traktor remains the definitive way to force its latest collection state to disk.

Start by adding the exact stereo master and four matching stems to the app. Add them individually, select several files together, import all five files from one folder, or choose Import Stems Folder after selecting the master. Review and verify all five assignments before the Traktor handoff begins. If the master is not already analyzed, choose Open Traktor & Show Master. The app opens Traktor and brings Finder to the foreground with the exact master highlighted. Drag it into Traktor's Track Collection, not onto a deck, and analyze it. Then return to the Packager and follow the orange Close Traktor & Verify / Install action. Show Master in Finder remains available whenever a master is loaded.

If linked stems already exist for that master, the app asks before replacing them. A timestamped .bak file is a safety backup of the previous linked Stem file, not a second active Stem set.

Traktor must close before the app edits collection.nml. Follow the orange next-action button. The app asks Traktor to close, verifies the latest saved collection, installs the stems only if the master is present and analyzed, and reopens Traktor. Traktor may briefly say Updating Settings while saving its collection; that is expected.

After installation, use the same linked Traktor collection entry for both versions. Choose Load as Track—or hold Shift while dragging the entry to a deck—to hear the original stereo master. Choose Load as Stem for the four linked stems. Do not import the master again; doing so can create a confusing duplicate entry.

SAFETY AND RECOVERY

Lossless Linked Stems modifies Traktor's collection.nml and configured Stems folder. Before making active changes, the app creates a timestamped collection backup beside collection.nml. If an existing linked Stem file is replaced, its timestamped .bak backup is stored beside the active Stem file. Keep Traktor closed when restoring either backup.

Maintain your own current backup of the Traktor collection and music library. The app's backups are an additional safeguard, not a substitute for your normal backup. The software is provided as-is under the MIT License. Source audio files are never altered.

MAC PRIVACY & SECURITY

This free build is not Apple-notarized. Only open a Privacy & Security section after macOS displays the matching warning. Opening a settings pane does not create a permission entry by itself.

If the installer says Terminal was prevented from modifying apps, open App Management and enable Terminal. Terminal may not appear there until macOS has actually blocked an installation attempt. This permission is needed only when installing or replacing Traktor Stem Packager in the Applications folder.

Closing Traktor does not require Automation permission. The app first sends Traktor a normal quit request. If Traktor remains open, the app brings it forward and asks you to quit it with Traktor Pro > Quit Traktor Pro 4 or Command-Q. Keep Traktor Stem Packager open; it detects the closure and continues automatically.

Open Traktor / Bring Traktor Forward remains available in the app header as a neutral convenience control. Orange is reserved for the required next workflow action.

PREFERENCES

Choose Traktor Stem Packager > Settings to control which workflow appears at launch, whether Traktor opens after creating an AAC Stem file, and whether the User Guide appears at launch. "Remember Last Used" is the default startup choice.

The selected Traktor Collection and Stems folder are remembered between launches. You can change either location for another Traktor installation or an external drive. If a saved drive is disconnected, the app marks it unavailable and keeps the selection instead of silently switching to another folder. Use Reset to Detected Defaults to return to the automatically detected locations.
