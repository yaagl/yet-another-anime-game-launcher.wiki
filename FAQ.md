yet-another-anime-game-launcher FAQ
---

### 1. The game is downloading so many zip pieces, how many does it need to download?

The game is not downloading over and over again. If you look carefully, you'll see it's written .zip001, then .zip002, then .zip003, etc. Depending on the game size, the amount of zip files you'll download will vary. It can take up to 10 zip files to download a whole game. 

### 2. How much space do I need?

Same as the PC version, but double the space for initial install. (Examples below are Genshin Impact and the size could change anytime)

### 3. Why don't I have enough space?

- 100G total
- split into several 10G .zip files
- 200G free space for initial install

As the version 5.0, the game itself is around 100Gb to 120Gb depending on how many language packs are installed. It comes with several 10G zip pieces. Said that, you need twice the space to install: It will download the game, unzip, and then delete the zips, so you'll have half of the space back.

---

### 4. What is crossover? And what is wine?
[Wine](https://www.winehq.org) is a windows compatibility layer, it translates instructions from windows to other OS so the software can run at near native speeds without the need of an entire Windows installed.
[Crossover](https://www.codeweavers.com/crossover/) is a windows compatibility layer, that uses [Wine](https://www.winehq.org/). To be specific, they're the guys responsible of funding a good part of the [wine](https://www.winehq.org/) project. 

---

### 5. Is wine a virtual machine?
Sort of. A virtual machine such as [Parallels](https://www.parallels.com) virtualize an entire operating system, so you'll need a portion of your hardware to run this operating system. While [wine](https://www.winehq.org/) will reuse your actual operating system assets since you're only translating the instructions needed.<br>
Worth noting some games are known to run quite well under Parallels if you own a machine with enough RAM.

---

### 6. Is wine emulation?
No. Emulation means you have to recreate an entire machine inside another. You have to make your software thinks it's another machine. For example, a Super Nintendo have a total different hardware of your actual machine, so you need an entire software "enclosure" to make your ROM actually thinks you have a real machine. A virtualization will only translate the necessary instructions to run what you need.<br>
Let's use a better example, do you know Windows can't run 32bit applications? That's right, it doesn't, it needs a compatibility layer called **Windows on Windows64** which is a bunch of 32bit dlls to make this happens (if you have a windows install, there's a folder called SYSWOW64 inside your windows folder), wine does exact the same thing but for windows applications being able to run in other OS.

---

### 7. How much RAM do I need?

First thing you should know: RAM is your physical ram, and VRAM is your graphics card ram.<br> 
Crossover wine gives more performance in some situations, but you need 16G of RAM (for both Apple Silicon and Intel).

**Apple Silicon (Mac with ARM processors):**

	RAM and VRAM are shared (the arm processor automatically divides the ram and vram). 

**Intel Macs:**

	If your GPU is intel, VRAM and RAM are probably shared.
	If you have an ATI/AMD dGPU, you have dedicated VRAM.
	As far as we know, Nvidia dGPUs aren't supported (Metal 2 is a requirement for dxvk-macOS).
	Additionally, the bare minimum of VRAM needed is 2G.

---

### 8. Does it run on my machine?

What machine? What model? What CPU? What GPU?<br>
Intel Macs? Do you have a dGPU (dedicated GPU) or an Intel one?<br>
We need this kind of information, we can't read your mind.

---

### 9.	The game runs too slow.

Try this:

- Disable volumetric fog (it can introduces more lags than benefits)
- Disable or set to a minimum possible shadow quality
- Disable Dynamic Character Resolution

If still slow, those will degrade the graphics but it will give you more performance:

- Disable or set to a minimum possible for antialias
- Decrease Render Resolution

---

### 10. Can I download YAAGL on an external storage?

Yes. Make sure the drive is formatted as APFS.
Also, make sure you have at least 100G free space internally for the unzip to work. Otherwise you'll stuck at decompressing files.

---

### 11. Can I run mods? (Custom skins, fps unlock etc.,)

Maybe. The question is, should you?
Mods need to be run inside the same wineprefix of genshin, which yaagl doesn't support.
Also, worth noting since you're changing a game behavior and an internal structure of the game, it can be considered an "abnormal behavior" by the server anti-cheat and you don't want that.
Please do not ask us for help on this subject.
**We have no plans on implementing anything that goes further than running the original game and if some kind of external software does not work out of the box, please do not ask us for support for that matter.**

---

### 12.	How do I get rid of the HUD?

Open the settings in the launcher and make sure all HUD options are disabled.

---

### 13.	Does YAAGL work on MacOS Sonoma?

Yes. But for ARM(M1, M2, M3 etc.) Macs, you will need Sonoma 14.4 or later.

---

### 14.	Why is dragonspine so unstable?

Dragonspine is known to be unstable sometimes, but your mileage may vary. Some people don't have the same instabilities there.

---

### 15.	Is YAAGL safe? Is there a risk of a ban?

You're playing on an unsupported platform, so there's always a risk of ban (it's up to the game developers starting a ban wave against everyone not running on a supported platform).<br>
Yes, playcover is also considered an unsupported platform.<br>
There's no observed bans specifically for running GI on Mac thought.

---

### 16.	GI doesn’t play sound on my headphones

You should plug in your headphones before you start the game.

---

### 17.	Game crashes when I try to download a different voiceover

The solution may vary from person to person, but most of the time trying on a different wine version solves the issue. If it doesn’t work on any wine versions available on YAAGL, please refer to [discord support channel](https://discord.com/channels/1085010808678912090/1091003550181621762).

---

### 18.	Crossover does not show on YAAGL settings

Make sure you have installed crossover properly in /Applications and have opened at least one time.<br>
Make sure the app is named exactly "CrossOver". Close the launcher, reopen, and check if the crossover option is there. Note that it is preferable to have at least 16 GB of RAM to expect good performance with crossover wine. 

---

### 19.	What does Retina Mode do?

Retina mode is a native scaling for macOS. Since the game isn't designed with macOS in mind, you need a mode to adapt the game resolution to your native resolution, Retina covers that.<br>
It's safe to try.

---

### 20.	Can I have more than 60 FPS?
	
To unlock FPS, you have to patch the game and there's a risk of this be detected as an "abnormal behavior" by the server anti-cheat and you don't want that.<br>
Is it possible? Yes, but the chances of getting banned increases considerably.

---

### 21.	Hey version X is already out. / When will YAAGL be updated for “X” version?

YAAGL provides a way to play GI on mac, which is an unsupported platform and it depends on 3Shain to have time to update. If you're in a hurry to play in the first minute, use a supported platform.

---

### 22.	I can’t see my password / Verification box is not showing

Try typing in your password first. For some users, it is invisible.<br>
Also, make sure you have the disable AC patch checkbox unchecked.

---

### 23.	Why does the game freeze so much? / The game freezes at a certain cutscene.

Since you are playing on an unsupported platform, there might be some compatibility issues. If the problem persists on different version of wine including crossover, you should play on a different platform first and skip the part you have problems with.<br>
Ex.: Playcover or on an officially supported platform.

---

### 24.	Do I have to hide my UID?

Yes. We love to see screenshots, even more if you manage to provide one for a bug report or support, but make sure your UUID isn't there, you may eventually increase your chances of being identified as someone playing on an unsupported platform.

---

### 25. It says "Yaagl OS cannot be opened because the developer cannot be verified".
It's because macOS have some security measurements to execute anything that doesn't come from App Store. Go to the Settings, Security and click in "Open Anyway".<br>
Or right click, hold control and click Open.

---

### 26. It says "failed to initialize graphics"
Go to the launcher and try other wine versions.

---

### 27. I have a weird error not listed here.
You can try this:.<br>
Make sure the launcher is closed, then go to **/Users/yourusername/Library/Application Support/** and delete the Yaagl folder and try again.

---

### 28. How do I use PlayCover?
Join the [official PlayCover Discord](https://discord.gg/RNCHsQHr3S) if you need support.

---

### 29. Commands return non-zero code?
Like all the unresolved errors, we still haven't figure out what causing this but fresh install of MacOS seems to be fine.

However, if you get the below or anything about /etc/hosts permission, please avoid using CleanMyMac or poor/sus antivirus. 
```sh
StdErr:
0:3007: execution error: /bin/sh: /etc/hosts:
Operation not permitted (1)
```

If you have to use a cleaner, [Pearcleaner](https://github.com/alienator88/Pearcleaner) and the timeless classics [Onyx](https://www.titanium-software.fr/en/onyx.html) exist. And they are free of cost.

---

### 30. What does AC Patch or Workaround 3 do?
Turning on and off anti-cheat patches. In some cases it will allow the game to run even when YAAGL isn't updated to support latest game version yet. However, when AC is off, web features will be inaccessible. You usually don't have to touch Workaround 3.

---

### 31. Stuck on Verification Screen?
Make sure you're using the correct version of YAAGL. YAAGL OS is for oversea players. The other version without the OS is for China, Taiwan, Hong Kong players. Also, you may try with or without VPN on. Or AC-patch on/off. Make sure you have stable internet and firewall isn't blocking anything.

---

### 32. Does YAAGL works with older MacOS version?
In theory it should. Try it and tell us.

---

### 33. HI3 launched for MacOS, what this means to yaagl?
Short answer: Nothing. 
Long answer: The Official HI3 app is an ipad app using catalyst. Which is fine, but keep in mind that isn't a native macOS nor have any optimizations for macOS on arm. It just happens to work on macOS on arm because catalyst provides the API for this to happens (just like playcover). With all said, doesn't mean that a native macOS is coming or not, only "the anime company" can answer that.

---

### 34. How do I uninstall?
Drag yaagl from Application folder to the bin, then delete folder `~/Library/Application Support/Yaagl` or `~/Library/Application Support/Yaagl OS` if you are using oversea version.

---

### 35.	I have an issue not listed here

If you have a visual error or something that is breaking for no reason, go to [discord and use the support channel](https://discord.com/channels/1085010808678912090/1091003550181621762). If you think it's a software issue and you're capable of debugging further, [use github issue tracker instead](https://github.com/3Shain/yet-another-anime-game-launcher/issues).<br>
Also, make sure you're clear, explain with details, give detailed information of the model of your mac, we can't read your mind and guess your problem. Don't create issues with "Help me" or "I have a problem" with the subject, try to use a subjective text about your problem, help us help you.

---

### 36. I don't understand this FAQ, I just want to play the game.

Note this is a hack, developed by 3Shain using his free time, to make people who runs macOS, which is an unsupported platform, being able to run the game. If you're incapable of making a little effort to understand what is written here or to report a problem with enough information of your error, we suggest you to stick to a supported platform such as Windows or a mobile one.