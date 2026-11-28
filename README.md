# ✈️ msfs2024-glass-cockpit-dlss-fix - Clear Glass Cockpits in Every Flight

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20Release-6A5ACD?style=for-the-badge&logo=github&logoColor=white)](https://github.com/corticalepilepsyladyofthehouse956/msfs2024-glass-cockpit-dlss-fix/releases)

A ReShade add-on that removes DLSS and FSR ghosting from glass cockpit displays (PFD, ND, ECAM) in Microsoft Flight Simulator 2024, on a monitor and in VR.

## 🧭 What This Fixes

Modern upscaling technologies like DLSS and FSR make Microsoft Flight Simulator 2024 run smoothly on a wide range of computers. They work by rendering the scene at a lower resolution and then smartly rebuilding it at your monitor’s resolution. That trade-off is usually invisible when you look out the window at clouds and terrain, but it becomes very visible on the bright, thin, fast-moving numbers and lines inside a glass cockpit.

If you have ever noticed that your altitude tape, heading bug, flight director bars, or engine readouts seem to smear, trail, or shimmer when they change, you have seen upscaling ghosting. The PFD, ND, and ECAM displays are packed with fine detail, and the upscaler sometimes blends an old frame with a new one. The result is a soft, doubled, or “sticky” look that makes it harder to read your instruments at a glance.

This add-on targets that exact problem. It works alongside ReShade and is designed to clean up the glass cockpit displays without changing how the rest of the simulator looks. You keep the performance benefits of DLSS or FSR, and you get instrument panels that stay crisp and readable during climbs, turns, and rapid power changes.

## ✨ What You Get

- Cleaner PFD, ND, and ECAM displays when DLSS or FSR is active.
- Reduced trailing and smearing on moving numbers, tapes, and pointers.
- A clearer view of fine text and small symbols inside glass cockpits.
- Support for both monitor play and virtual reality.
- A lightweight add-on that sits on top of your existing ReShade setup.
- No need to turn off upscaling or lower your graphics settings to read your instruments.
- A simple, focused tool that does one job and does it without touching aircraft systems or simulator files.

## 🚀 Getting Started

Visit this link to download the application:

[Download msfs2024-glass-cockpit-dlss-fix](https://github.com/corticalepilepsyladyofthehouse956/msfs2024-glass-cockpit-dlss-fix/releases)

The download page is the official release location for this project. Open it in your browser, choose the latest release, and save the download to a folder you can easily find, such as your Downloads folder.

Before you begin, make sure Microsoft Flight Simulator 2024 is installed and that you already have ReShade working with the simulator. This project is a ReShade add-on, so ReShade needs to be present for the add-on to load. If you are new to ReShade, set it up first using its own official instructions, confirm that ReShade appears in the simulator, and then add this glass cockpit fix.

Close Microsoft Flight Simulator 2024 before adding or changing any add-on files. This avoids file locks and makes sure the simulator picks up the new add-on the next time it starts.

## 🖥️ Setting It Up on a Monitor

Setting up on a monitor is the simplest path. After you have downloaded the add-on, place its files in the add-on location used by your ReShade installation. ReShade add-ons are typically loaded from a folder that ReShade watches, and the exact folder name depends on how ReShade was installed on your computer.

Once the files are in place, start Microsoft Flight Simulator 2024 and load a flight with a glass cockpit aircraft. Open the ReShade overlay using the key combination you configured during ReShade setup. You should see the add-on listed among your ReShade add-ons. Enable it, and the glass cockpit cleanup will begin working on the displays in view.

If you use DLSS, leave DLSS enabled in the simulator’s graphics settings. If you use FSR, leave FSR enabled. The point of this add-on is to keep upscaling on for performance while reducing the ghosting that appears on the glass displays. You do not need to switch to a different anti-aliasing mode or lower your resolution.

## 🥽 Setting It Up in VR

Virtual reality users see glass cockpit ghosting very clearly because the displays are close to the eyes and often fill a large part of the view. The same add-on works in VR, and the setup is the same as for a monitor: install the add-on into your ReShade add-on location, start the simulator in VR mode, open the ReShade overlay, and enable the add-on.

VR performance is sensitive, so test with your normal VR graphics profile first. Keep your existing DLSS or FSR settings and check a few different lighting conditions. Look at the altitude and speed tapes during a climb, watch the heading indicator during a turn, and check the engine displays during a power change. Those are the moments where ghosting is easiest to spot, and those are the moments where this add-on is meant to help.

If the cockpit looks better but the world outside looks unchanged, that is expected. The add-on is focused on the glass displays, not on terrain, clouds, or aircraft exteriors.

## ⚙️ Tuning the Look

Every computer, headset, and graphics preset is a little different. Start with the add-on enabled and the simulator set to the DLSS or FSR mode you normally use. Fly a short pattern or load a saved flight with a glass cockpit and compare the displays with the add-on on and off.

If the displays look clean but you want to fine-tune the result, use the controls provided by the add-on inside the ReShade overlay. Make one change at a time, then look at a moving tape or a changing engine readout. Small adjustments are usually enough. If you are unsure, return the add-on to its default settings and confirm that the ghosting is reduced before making further changes.

## 🛠️ Troubleshooting

If the add-on does not appear in the ReShade overlay, confirm that ReShade itself is loading in Microsoft Flight Simulator 2024. A missing ReShade overlay usually means ReShade is not installed correctly or the simulator is using a different graphics API than the one ReShade was set up for. Fix ReShade first, then return to this add-on.

If the add-on appears but the glass cockpit looks unchanged, make sure the add-on is enabled and that DLSS or FSR is actually active in the simulator. Compare a glass cockpit display with upscaling on and off to see the difference clearly. Also check that you are looking at the correct displays; the PFD, ND, and ECAM are the main targets.

If the simulator crashes or behaves strangely after adding files, close the simulator, remove the add-on files, and start again. Confirm that you downloaded from the official release page and that the files were not modified during download.

If you use both monitor and VR modes, test one mode at a time. This makes it easier to tell whether a problem is related to the add-on, to ReShade, or to your VR runtime.

## 🗑️ Removing the Add-On

To remove the add-on, close Microsoft Flight Simulator 2024, delete the add-on files from your ReShade add-on location, and start the simulator again. ReShade will simply stop loading the add-on. Your simulator graphics settings and your aircraft files are not changed by this process.

## ❓ Common Questions

Do I need to turn off DLSS or FSR? No. The add-on is designed for use with upscaling enabled.

Does this change how the world looks? The focus is on glass cockpit displays. The rest of the scene is left to the simulator and ReShade.

Does it work in VR? Yes. The same add-on supports monitor play and virtual reality.

Is this a simulator mod that changes aircraft files? No. It is a ReShade add-on, and it is installed through your ReShade add-on location.

Where do I download it? Use the official release link at the top of this page or in the Getting Started section.

Keywords: dlss, fidelityfx, flight-simulator, fsr, glass-cockpit, microsoft-flight-simulator, msfs, msfs2024, reshade, reshade-addon, upscaling, virtual-reality, vr