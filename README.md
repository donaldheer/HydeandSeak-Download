# Hyde and Seak

A sneaking game for Windows, for one player. You are a raccoon in a moonlit back yard with two monsters: the Hyde, which can't be seen in the shadows, and the big Seak. Steal five shiny trinkets, or knock both monsters out, before they catch you. Every round you win brings one more of each.

**[Download Hyde and Seak for Windows](https://github.com/donaldheer/HydeandSeak-Download/releases/latest/download/HydeAndSeak-Setup.exe)** (about 175 MB)

![The raccoon in the yard, with the Hyde on the left and the Seak on the right](yard.png)

> **This game is gory.** A player who is caught three times is torn apart and eaten on screen, over and over, until you start a new game or quit. It is not meant for young children.

This is an early test version, so expect rough edges.

## Install it

1. Click the download link above and open `HydeAndSeak-Setup.exe` when it has arrived.
2. Windows will probably warn you, because the program isn't signed. A signature costs money every year and this is a hobby game. The warning means that Windows doesn't know who made the program, not that it found something wrong.
   - If your browser holds the download back, open its download list and choose **Keep**.
   - If you see "Windows protected your PC", click **More info**, then **Run anyway**.
   - Only do this if you got the link from someone you trust. Some PCs with Smart App Control turned on don't allow unsigned programs at all, and then the game won't work there.
3. A message tells you that this is a local install only. Click **OK**, accept the folder or choose another, and click **Unpack**. Then click **Play**.

To play again later, open `HydeAndSeakTester.exe` in that folder.

**It only unpacks files into that one folder.** It adds no shortcuts, needs no administrator password and changes nothing else on your computer. **To uninstall, delete the folder.** Playing the game leaves only an empty folder and a small graphics cache in Windows' own folders. If the game crashes, a crash report and a few settings can stay behind too.

**You need:** 64-bit Windows 10 or 11, about 700 MB of free space, a mouse and a keyboard. A PC with its own graphics card is best. The game hasn't been tried on many computers yet.

## Play it

There are two ways to win a round:

- Collect all five trinkets and bring them to the hole in the fence where you came in. They glint when light falls on them. Walk over one to pick it up.
- Knock out every monster, so that all are down at the same moment. A monster wakes up after 30 seconds.

After a win, press Enter for the next round, with one more Hyde and one more Seak. Being caught three times ends the game. So does sitting in a cage with nobody left to let you out.

There are two places to play, the yard and the much bigger Hedge Maze. Choose one in the Esc menu.

| Key | What it does |
|---|---|
| Mouse, W A S D | look around, move |
| Shift | run: faster than the monsters, but noisy and tiring |
| Ctrl | sneak: silent |
| Space | jump, or wriggle loose while a monster carries you |
| E | hide in a bush or a hollow oak, pick things up (also the bear trap), open and shut doors, switch the patio lights, hold to open a cage |
| Left click | knock out, shoot the slingshot, throw what you carry, or set down the bear trap |
| Right click | wave |
| F | flashlight, once you have found it |
| + and - | zoom |
| Enter | next round, after a win |
| R | start a new game, also after you are killed |
| H | show or hide the help |
| Esc | menu: which level to play, music volume, sound effects volume and quit |

Some tips:

- With bare paws, a knockout only works from right behind a monster that hasn't noticed you. The frying pan on the tree stump and the folding chair work from any side.
- "?" over a monster means it is getting suspicious. "!" means it has noticed you.
- The Hyde can't be seen in the shadows, or anywhere dark while a cloud covers the moon, but it whispers when it is close and its eyes show when it looks your way. The flashlight shows it and stuns it for 5 seconds. That doesn't count as a knockout.
- The Seak can see a lit flashlight from far away.
- The Seak throws rocks at you if you climb on something it can't reach. Step aside or jump down.
- The bear trap knocks out whoever steps in it, even a monster that is chasing you, and you too, for 3 seconds. Its clank draws other monsters. Pick it up to set it again.
- The Seak is too tall for low places, such as under the picnic table.
- Out of stamina, you can't outrun the Seak. Save some for getting away.
- Look in the sheds and the outhouse for things to use. They lie somewhere else every round.
- Stay out of the camp fire. It knocks out monsters, and you too for 3 seconds.
- To change the speeds, the light, the number of monsters and much more, open `tester-settings.ini` in the game's folder with Notepad. The game makes that file the first time it runs, and it explains every setting.
