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
* PlayStation 4 Mad Catz Stratocaster and PDP Jaguar guitars.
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
* Xbox 360 controllers can cause framerate issues.
* Versions of Windows with random services removed ("debloated") won't work. This can not be fixed.

# Common Errors and Issues

## "Swap Device" and constant switching between controller and guitar icons

If you are using an Xbox 360 guitar, click the "Set up Xbox 360 Controller Hiding" option in the mapper
and follow the instructions.

## Application (.exe) not opening

If opening the .exe does nothing, try installing the .NET 8 Desktop Runtime from the Microsoft website.

Download from Microsoft: https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.4-windows-x64-installer

## Overdrive doesn't work with my guitar

Fortnite Festival only supports deploying overdrive with tilt right now - which can be finicky depending on your guitar. Remapping Select/Back to overdrive might come at a later date.

## Mapping succeeds, but guitar inputs don't work in Fortnite

Make sure "Ignore Controller Input" is turned **OFF** in the Mouse and Keyboard settings on Fortnite. Also make sure you don't have any Xbox services uninstalled.

## Xbox 360 controller inputs are mapped weirdly/wrong

Either close Steam or disable all the external gamepad settings in Steam's controller settings.

## "Failed to create synthetic controller. (HRESULT: 80070005)"

Emulating controllers requires Developer Mode to be enabled in Windows
Settings.

**Windows 11:** Settings -> System -> For developers -> Developer Mode

**Windows 10:** Settings -> Update & Security -> For developers -> Developer Mode

## "Failed to initialise GipSyntheticEx. ... (0x8007007E)"

You might need to install the Visual C++ Redistributable, from Microsoft: https://aka.ms/vs/17/release/vc_redist.x64.exe

## "Failed to create synthetic controller. (HRESULT: 80070422)"

This error, and other related ones, are caused by the "Xbox Accessory Management Service"
or other Xbox Gaming Services components on your computer not working properly. Double check
that the Xbox Accessory Management Service isn't disabled in your Windows Services list.

Do note that, due to often removing critical components like this, I will not provide
any support to users using 'debloated' or otherwise modified Windows installs on the issue
tracker.

## "Failed to initialise GipSyntheticEx. (00000001)"

This likely means your Windows version is either too old or too new to be
patched to emulate a guitar controller. Make sure you've got the latest updates
from Windows Update - if you do, and it still doesn't work, then file an issue report on the
[issues tracker](https://github.com/InvoxiPlayGames/FestivalInstrumentMapper/issues)
and include your Windows build version (displayed at the bottom of the window).

# I'm having an issue that isn't on this page.

Go to the [issue tracker](https://github.com/InvoxiPlayGames/FestivalInstrumentMapper/issues)
and report it there - if somebody else has reported it, please provide info on their issue report!
