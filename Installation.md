## What to Back Up?

### Backup Locations
- External drive
- Cloud storage

### Items to Back Up Suggestions
- Media (Pictures, Screenshots, Videos)
- Documents & Files
    - Virtual disks
    - Emergency drivers (e.g., Wi-Fi drivers)
    - Bitwarden password-encrypted vault
    - WhatsApp chat backups
    - VSCode settings and extensions
    - Browser bookmarks, extensions, and settings
    - Extension settings
    - Portable apps
    - Virtual Machines
    - Game saves and worlds (e.g., Minecraft)
    - Emulators and their settings

## Downloading the ISO

**[Latest from official Microsoft ↗](https://www.microsoft.com/software-download/windows11)**

**[Get old versions from MassGrave ↗](https://massgrave.dev/genuine-installation-media)**

## Create a Bootable USB Media

To create a bootable or multi-ISO USB drive, use one with at least 16–32 GB capacity. While there are several methods to create a bootable USB drive, the most practical are:

1. [**Balena Etcher**](https://etcher.balena.io/): This option transforms your entire USB drive into a specific installation medium using the downloaded .iso file. Note that you can't add other files to the drive, as everything will be deleted and converted to installation media only.
2. [**Ventoy**](https://www.ventoy.net/en/index.html): I recommend this option. It allows you to include multiple systems, create backups, and store files without limiting the USB drive to a single task. This versatility makes your drive multi-functional.

## Use an `autounattend.xml` file

You can automate the process of installation still more! And then you can use **[this website ↗](https://schneegans.de/windows/unattend-generator/)** to generate the autounattend file by just “asking questions”. Pretty ease and modern.

Use the template file to make things easier, remembering that I selected personal programs and settings. **[autounattend.xml ↗](https://github.com/lpndev/wpis/blob/main/config/setup/autounattend.xml)**

## Configure Ventoy (in the usb) to work with `autounattend.xml` file

Our folder structure should look like this:

```plain
ISO/     # Store image files (.iso) here
TOOLS/   # Place various utilities here, such as:
    CONFIG/   # Location for **autounattend.xml** file;
    DRIVERS/  # Store external drivers here if needed, or even apps.
```

Create a file named `ventoy.json` and paste the following content into it:

```json
{
  "control": [{ "VTOY_DEFAULT_SEARCH_ROOT": "/ISO" }],
  "auto_install": [
    {
      "image": "/ISO/image_name_here.iso",
      "template": ["/TOOLS/CONFIG/autounattend.xml"]
    }
  ]
}
```

## Uninstall Edge first

Using our `autounattend.xml` file, we were able to enable Edge to be uninstalled outside of the European Union, and for it to work properly, it must be uninstalled first.

> [!WARNING]
> **[Does not work on 24H2 ↗](https://github.com/cschneegans/unattend-generator/issues/81)**.

## Update system

First, we should fully update the system, including Microsoft Store apps, before proceeding with any other tasks.

## Activate system

Activate Windows using your official key, or if you have problems, try using this **[temporary solution ↗](https://github.com/massgravel/Microsoft-Activation-Scripts)**.

## Using WPIS to Debloat

If the `wpis.zip` file is not in the Downloads folder (it should be automatically downloaded by a script in the `autounattend.xml` file), run the following command:

```powershell
Invoke-WebRequest -Uri 'https://github.com/lpndev/wpis/releases/latest/download/wpis.zip' -OutFile "$env:USERPROFILE\Downloads\wpis.zip"
```

> [!IMPORTANT]
> Don't Forget: When my script finishes running, the Chris Titus WinUtil tool will open. Once it does, import the tweaks.json and ooshutup10.cfg files into the tool.

## If using NVIDIA: Removing Default NVIDIA Drivers and Using NVCleanInstall

1. If Windows automatically installs NVIDIA video card drivers, remove them using DDU (Display Driver Uninstaller).
2. After running DDU and uninstalling the current NVIDIA drivers (if the system has auto installed), we will now install the NVIDIA drivers from scratch using NVCleanInstall.

Here are some useful videos showing how to use DDU and optimize NVIDIA:

**[Boost Frames SIGNIFICANTLY Using DDU ↗](https://youtu.be/s2abMHbNBAs)**

**[Best Nvidia Driver For Performance | Benchmarks and Optimizations ↗](https://youtu.be/F15W9KwZjhc)**