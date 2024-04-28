# What is this?

FestivalInstrumentMapper maps a variety of Guitar Hero and Rock Band instruments
as Xbox One guitars, for usage in Fortnite Festival's new plastic/"pro" modes.

**This is an unofficial third-party tool, provided with NO WARRANTY OR GUARANTEE.
This utility is not associated with or endorsed by Epic Games, Inc.**

# Will I get banned?

**No guarantees are provided - I am not responsible if you do get banned.**
That being said, this utility does not patch Fortnite itself, nor does it do
anything a cheat would do - in theory it will see this as a regular Xbox One
controller, so the risk of being banned is very slim.

# What instruments are supported?

Currently:

* Santroller guitars, programmed to HID mode.
  * This includes RetroCultMod adapters.
* Wii Rock Band guitars.
* Any Xbox 360 guitars, both wired and wireless.\*
  * This includes Wii Guitar Hero guitars, emulated via [WiitarThing](https://github.com/TheNathannator/WiitarThing).
* Raphnet Wiitar adapters.
* PlayStation PDP Riffmaster guitars *set to PS4 mode.*
* PlayStation 4 Mad Catz Stratocaster and PDP Jaguar guitars. (Untested)
* PS3 Rock Band and Guitar Hero guitars. (Untested)

\* For Xbox 360 instruments, you **must** Set up Xbox 360 Controller Hiding with the link before mapping your guitar.
Not doing this will cause both controllers to be detected, meaning you spin around over and over.

# How do I get my Santroller / RCM / Arduino guitar or adapter working?

Open the Santroller configurator, or the configuration tool given to you by
the creator of your guitar or adapter, and change the "Windows Controller Mode"
from "XInput" to "HID Game Controller".

Doing this is highly recommended, as XInput mode can be buggier than HID.

# What are the known issues?

* Whammy and tilt, for overdrive activations, can be tempremental.
* Sometimes the app won't fully close and will be stuck in the background.

# Common Error Codes

## "Failed to create synthetic controller. (HRESULT: 80070005)"

Emulating controllers requires Developer Mode to be enabled in Windows
Settings.

**Windows 11:** Settings -> System -> For developers -> Developer Mode

**Windows 10:** Settings -> Update & Security -> For developers -> Developer Mode

## "Failed to initialise GipSyntheticEx. (00000001)"

This likely means your Windows version is either too old or too new to be
patched to emulate a guitar controller. Make sure you've got the latest updates
from Windows Update - if you do, and it still doesn't work, then file an issue report on the
[issues tracker](https://github.com/InvoxiPlayGames/FestivalInstrumentMapper/issues)
and include your Windows build version (displayed at the bottom of the window).

# I'm having an issue that isn't on this page.

Go to the [issue tracker](https://github.com/InvoxiPlayGames/FestivalInstrumentMapper/issues)
and report it there.
