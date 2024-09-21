### <div style="text-align: center;"> yet-another-anime-game-launcher FAQ 常见问题解答


###### 注：以下诸多内容均以国际服版本作为测试。国服可能略有不同，详细内容请到QQ群咨询。

</div>

---

### 1. 游戏下载了那么多zip文件，总共需要下载多少？
### 2. 我需要多少储存空间?
### 3. 为什么我没有足够的储存空间？

至5.0版，游戏本身已接近 100 至 120 G，并由几个 10 G 的压缩文件组成。并且，你需要两倍的空间来安装游戏（大约 200 G）：yaagl会先下载游戏，解压缩，然后删除压缩文件，所以你会有一半的储存空间回来。

---

### 4. 什么是 crossover? 什么是 wine?

[Wine](https://www.winehq.org) 是一个 Windows 兼容层,它将指令从 Windows 转换到其他操作系统,由此 Windows软件经过wine可以以接近本机速度运行,而无需安装整个Windows系统。
[Crossover](https://www.codeweavers.com/crossover/) 是一个 Windows 兼容层，它使用 [Wine](https://www.winehq.org/). 具体来说，他们是负责资助 [wine](https://www.winehq.org/) 项目大部分资金的人。 

---

### 5. WINE 不是虚拟机吗?

有点像。像 [Parallels](https://www.parallels.com) 这样的虚拟机会虚拟整个操作系统，因此您需要一部分硬盘来运行此操作系统。[wine](https://www.winehq.org/) 将运用实际的操作系统，它只翻译所需的指令。<br>
值得注意的是，如果你拥有一台有足够RAM的设备，那么有些游戏会在 Parallels 下运行得非常好。

---

### 6. WINE 不是模拟器吗？

不是。模拟意味着您必须在另一台计算机中重新创建整个计算机。你必须让你的软件认为这是另一台机器。例如，超级任天堂有一个与实际机器完全不同的硬件，所以你需要一个完整的软件"外壳"来让你的ROM实际上认为你有一个真正的机器。虚拟化只会转换必要的指令以运行您需要的内容。<br>
让我们举一个更好的例子，你知道 Windows 不能运行32bits应用程序吗？没错，它需要一个名为  **Windows on Windows64** 的兼容层,它是通过一堆 32 bits dlls 来实现的（如果你安装了 Windows，则 Windows 文件夹内有一个名为SYSWOW64的文件夹）,wine的操作方法是完全相同的,但对于能够在其他操作系统中运行的 Windows 应用程序而言。

---

### 7. 我需要多少RAM（物理内存）?

首先你应该知道：RAM是你的物理 ram，VRAM是你的显卡ram。<br> 
Crossover 在某些情况下性能更高,但您需要16G RAM。

**Apple Silicon:**

	RAM和VRAM共享 (系统自动划分ram和vram). 

**Intel Macs:**

	 如果你的 GPU 是 intel 的, VRAM 和 RAM 应该共享.
	如果你有 ATI/AMD dGPU, 你有专属 VRAM.
	据我们所知,其不支持 Nvidia dGPU（Metal 2 是dxvk-macOS的需求）
	此外,所需的最低VRAM为2G。

---

### 8. yaagl 能在我的机器上运行吗?

什么机器？什么型号？什么CPU？什么GPU?<br>
英特尔Mac？你有dGPU（专用GPU）还是英特尔的？<br>
我们需要以上信息来回答此问题。

---

### 9.	游戏运行得太慢了.

试试这个：

- 关闭体积雾（它会带来比效益更多的滞后）
- 关闭或调为最小可能的阴影质量

如果速度仍然较慢，以下方法会降低图像质量，但会提高性能：

- 关闭或调为最小可能的 antialias
- 降低分辨率

---

### 10. 我可以在外部硬盘上下载YAAGL吗?

可以。确保驱动器的格式为APFS。并且确保内置硬盘上有足够空间来解压新下载的游戏文件。否则会卡在 “正在配置环境”。

---

### 11. 我可以运行mods吗?  
  
也许吧。问题是，你该吗？  
Mods需要在相同的genshin wineprefix中运行,这是yaagl不支持的。  
另外，值得注意的是，由于你正在改变游戏的内部结构，它可能被服务器反应为"异常行为"从而导致账号封禁，而你肯定不希望这发生。

---

### 12.	如何摆脱左上角HUD？

打开yaagl应用程序中的设置，并确保关闭所有HUD选项。

---

### 13.	YAAGL可以在MacOS Sonoma上运行?

可以。但是 M 系列 Mac 的系统要更新到至少 14.4 以后。

---

### 14.	龙脊雪山为何如此不稳定？  
  
龙脊雪山有时是不稳定的，但每个人的情况不同。

---

### 15.	YAAGL是否安全？是否存在封禁风险？

你在一个非正式的平台上玩游戏，所以总有被封禁的风险（这取决于游戏开发者对所有非正式平台上玩的人发起封禁浪潮）。<br>
是的，Playcover也被认为是一个不支持/非正式的平台。<br>
但是没有观察到专门针对Mac的封禁。

---

### 16.	耳机里没声音

在打开游戏之前，你要先插上耳机。

---

### 17.	下载不同配音时游戏闪退

解决方案因人而异，但大部分时间尝试不同的wine版本就能解决问题。如果还是不能解决，请到[discord support channel](https://discord.com/channels/1085010808678912090/1091003550181621762) 或QQ群问一问吧。

---

### 18.	YAAGL设置上不显示crossover  

确保已正确安装 crossover 至 /Applications，并且至少打开了一次。  

确保 crossover 应用程序的名字是 ”CrossOver“。关闭应用程序，重新打开，然后检查是否存在crossover选项。另外最好在有 16 GB 物理内存的电脑上使用 crossover wine，否则运行质量可能达不到预期效果。

---

### 19.	Retina 模式有什么作用?

Retina模式是macOS的本机缩放。由于游戏的设计不考虑macOS，因此您需要一种模式来使游戏分辨率适应您的本机分辨率，Retina对此进行了覆盖。  
可以试一试。

---

### 20.	可以达到 60 FPS 以上吗?
	
要解锁FPS，您必须对游戏进行更改，而服务器会将其检测为"异常行为",因此您不希望这样做。  
<br>
虽然做得到，但是被封禁的概率会大大增加。

---

### 21.	版本 X 已经出了 / YAAGL何时更新到 "X" 版本?

YAAGL提供了一种在mac上玩ys的方法，是一个不支持的平台，取决于3Shain有时间更新。如果您急于玩ys，请使用受支持的平台。

---

### 22.	无法看到密码 / 验证框不显示

请先输入密码。对于一些使用者来说是看不见的。<br>
另外，请确保未选中关闭AC修补程序选框。

---

### 23.	为什么游戏会卡住? / 游戏会在某个过场动画中卡住。

由于您正在不受支持的平台上游玩，因此可能存在一些兼容性问题。如果问题在包括crossover的不同wine版本上持续存在，应该先在不同的平台上玩，跳过有卡住问题的部分。<br>
例如：Playcover或在官方支持的平台上。

---

### 24.	我必须隐藏我的UUID吗?

是的。我们喜欢查看屏幕截图。如果您设法提供一个错误报告或支持，确保您的UUID被隐藏，否则您最终可能会增加在不支持的平台上玩游戏而被封禁的机会。

---

### 25. 它说"Yaagl OS无法打开，因为开发人员无法验证。"

这是因为macOS有一些安全措施来屏蔽任何不是来自App Store的内容。转至"Settings（设置）"、"Security（安全性）"，然后单击"Open Anyway"（仍然打开）。<br>
或者右键单击，或按住control键，然后单击"打开"。

---

### 26. 它显示 "failed to initialize graphics"

到应用程序尝试其他wine版本。

---

### 27. 我有一个奇怪的错误没有在这里列出。  

您可以试试：<br>
确保应用程序已关闭，然后转到 **/Users/username/Library/Application Support/**,然后删除Yaagl文件夹,然后重试。

---

### 28. 如何使用PlayCover?

如果需要帮助，请加入 [official PlayCover Discord](https://discord.gg/RNCHsQHr3S) 

---

### 29. 显示 “Commands return non-zero code” ?

像所有未解决的问题一样，我们仍然没有弄清楚是什么原因导致了这个。不过，如果显示有关 /etc/hosts 不能被修改等，请不要使用类似 CleanMyMac 的杀毒软件，其会阻止 yaagl 修改 /etc/hosts。
```sh
StdErr:
0:3007: execution error: /bin/sh: /etc/hosts:
Operation not permitted (1)
``` 
如果需要使用清理 Mac 的软件，推荐免费的 [Pearcleaner](https://github.com/alienator88/Pearcleaner) 和 [Onyx](https://www.titanium-software.fr/en/onyx.html)。

---

### 30. AC Patch 和 Workaround 3 有什么用？

打开和关闭防作弊补丁程序。在某些情况下，即使YAAGL尚未更新以支持最新的游戏版本，它也会允许游戏运行。但是，当AC关闭时，Web功能将无法访问。您通常不必管 Workaround 3。

---

### 31. 卡在验证屏幕上?

确保您使用的是正确版本的YAAGL。YAAGL OS是用于国际服玩家的。另一个没有OS的版本是针对中国、台湾、香港玩家。另外,无论是否打开VPN,您都可以尝试。或AC-patch打开/关闭。确保您拥有稳定的网络连接，并且防火墙不阻止任何内容。

---

### 32. YAAGL是否与较旧的MacOS版本配合使用?  

Intel Mac 的话理论上应该如此。可以试试看，然后告诉我们。M 系列 Mac 必须要Sonoma 14.4 以后。

---

### 33.	隔壁 hi3 出了 Mac 版本，这对 yaagl 意味着什么？

这不意味什么。现在出的正式的 Mac 版 hi3 只不过是 iPad 版通过 catalyst 在 Mac (注意必须是 M 系列 Mac，intel Mac 不支持）上运行。虽然这并非是什么坏事，但需要注意这不是原生的 Mac OS 程序也不具备任何对于在 Mac OS 环境中运行的优化。该程序之所以能在 Mac 上运行是依靠 catalyst 提供的 API （和 Playcover 一样）。因此，这不能说明一个 Mac OS 原生的版本是否会被推出。

### 34. 如何卸载?

将yaagl从Application文件夹拖到废纸篓中，然后删除文件夹 `~/Library/Application Support/Yaagl` 或 `~/Library/Application Support/Yaagl OS` （如果您使用的是国际服版本的话）。

---

### 35.	此处未列出的问题

请转到 [discord 并使用 support channel](https://discord.com/channels/1085010808678912090/1091003550181621762). 如果您认为这是软件问题，并且能够进一步调试， [使用 github issue tracker ](https://github.com/3Shain/yet-another-anime-game-launcher/issues).<br>

---

### 36. 我看不懂这个FAQ，我只是想玩游戏

这是一个非正式平台，由3Shain利用他的空闲时间开发，为了让使运行macOS的人，能够运行游戏。如果您不能努力了解此处写的内容，建议你使用支持的平台（如Windows或移动平台）。

