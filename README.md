<p align="center">
 <img src="assets/cover.webp" width="100%" alt="Americas Launcher for Windows x64 — GTA VI launcher" title="Americas Launcher · Windows community guide">
</p>

<p align="center">
 <strong>Switch GTA VI runners on Windows without moving your game folder.</strong><br>
 Americas Launcher keeps your builds, display settings and saves in one place.
</p>

<p align="center">
 <a href="https://bit.ly/americaslauncher" title="Download Americas Launcher for Windows"><img src="assets/download.png" alt="Download Americas Launcher for Windows" width="198"></a>
 &nbsp;
 <a href="https://github.com/isaac-btw/AmericasLauncher" title="Open the original Americas Launcher repository by isaac-btw"><img src="assets/github.png" alt="GitHub repository" width="128"></a>
 <br>
 <sub>133 MB &nbsp;·&nbsp; Windows 10/11, 64-bit</sub>
</p>

<p align="center">
 <a href="#inside-the-launcher" title="See the Home, Launch and Settings screens">Screenshots</a> &nbsp;·&nbsp;
 <a href="#install" title="Extract the archive and run the launcher">Install</a> &nbsp;·&nbsp;
 <a href="#first-launch" title="Use Quick Play and keep your saves safe">First launch</a> &nbsp;·&nbsp;
 <a href="#faq" title="Find answers about downloads, saves and runner setup">FAQ</a>
</p>

## Inside the launcher

A **runner** is the compatibility software that starts your game on Windows. Set one as your favorite in **Quick Play** to check for updates, build it and start your next session from Home.

<p>
 <img src="assets/home.webp" width="100%" alt="Home shows Quick Play, GPU recommendations and recent play time." title="Home screen with Quick Play and recommended runners">
</p>

<details>
<summary title="See the runner list and task log"><b>Launch</b> &nbsp;·&nbsp; Compare runners and follow a build</summary>

Open **Launch → Larp Based Runners** and select a card. Each runner has its own controls and log. When comparing two builds, keep the same game folder and display settings so you can tell what changed.

<img src="assets/runners.webp" width="100%" alt="The Launch screen with the Vodka runner selected and its task log below." title="Larp Based Runners with the Vodka card selected">

</details>

<details>
<summary title="See the launcher’s update preferences"><b>Settings</b> &nbsp;·&nbsp; Manage paths and updates</summary>

If you move your game, update **Game Folder** and **Game Executable** in Settings. Under **Launcher updates**, choose whether the app should install new versions on startup.

<img src="assets/settings.webp" width="100%" alt="Settings sidebar with Launcher updates selected and the Auto Update switch visible." title="Launcher settings and update preferences">

</details>

<br>

<img src="assets/road.webp" width="100%" alt="Windows setup" title="Windows setup for Americas Launcher">

## Install

Use **Windows 10 or 11, 64-bit**, with a Direct3D 12 graphics card and an internet connection for the first setup. The launcher pulls `winget`, the C++ build tools and Rust on its own — nothing to install by hand.

1. Download with the button above and extract the archive into a folder you keep.
2. Run **AmericasLauncher.exe**. It is self-contained: no .NET install, no dependencies to fetch.
3. In **Settings**, set **Game Folder** and **Game Executable** to your own unpacked game files.
4. Open **Launch**, pick a runner and press **Install**. Watch its log while the tools download; the first time takes several minutes.
5. Press **Play**. In game, **F1** opens the game's own settings menu.

If a runner gives a black screen or a crash, switch between Xbox Series X and S in Runner Settings, or try another runner.

### Windows warned me

SmartScreen shows “Windows protected your PC” on any new unsigned `AmericasLauncher.exe`. Click **More info**, then **Run anyway**. Download only from the button above — copycat repositories carrying this name are common.


## First launch

**Quick Play** on **Home** keeps the runner you used: check for updates, build and play from one card, without touching Settings again.

- **GPU recommendations** on Home say which runner suits your card before you commit.
- **Save** lists the save folder of every runner you used. Copy the one you need before switching runners.
- A runner that asks for a Series S or Series X profile wants it set before Play. LarpCity asks; pick one and keep it.


## FAQ

<details>
<summary title="Find the launcher after extracting"><b>Where is AmericasLauncher.exe?</b></summary>

Inside the folder you extracted. Run it from there — anywhere except `Program Files` or a synced drive.

</details>

<details>
<summary title="Check which files you need to supply"><b>Does the launcher download GTA VI?</b></summary>

No. You supply compatible game files that you legally own. The launcher does not provide games, keys or console SDK files.

</details>

<details>
<summary title="Find the current runner’s save folder"><b>What should I back up before changing runners?</b></summary>

Close the game, open **Save** and expand the runner you last used. Copy its save folder somewhere safe. Another runner may use a different location.

</details>

<details>
<summary title="Check for open sessions and unfinished builds"><b>Why is Play unavailable?</b></summary>

Check whether a session is still running. If the game is closed, return to the runner card and read the last lines of its log. An installation or build may still be in progress.

</details>

<br>

<p align="center">
 <a href="https://bit.ly/americaslauncher" title="Download Americas Launcher for Windows"><img src="assets/download.png" width="198" alt="Download Americas Launcher for Windows"></a>
</p>

<img src="assets/end.webp" width="100%" alt="" title="Vice City at sunset">

<p align="center">
 <sub>Americas Launcher by <b>isaac-btw</b>. This unofficial guide is independent of the launcher team and Rockstar Games.<br>
 Interface captures from the Americas Launcher documentation. GTA VI artwork © Rockstar Games.</sub>
</p>
