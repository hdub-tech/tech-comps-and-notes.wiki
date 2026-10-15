> [!NOTE]
> _This was whipped together quickly while doing some cramming, so you might see some notes and think "well why didn't you just research further?". Valid question. Answer: aintnobodygottimeforthat.gif. Seriously, I'm super pressed for time rn._
>
> _Also, probably doesn't belong in the "Programming Languages" category, I know. I didn't even have time to come up with better organization rn._

## Coming from Bash

I'm diving into Powershell but I have all the muscle memory of Linux commands. Here is a map of the ones I commonly use and some resources for those like me.

### Couple must know;s about `pwsh`

0. You can [install it on linux][pwsh-linux] (and MacOS), and play around by simply running `pwsh` (or `pwsh-preview`) if you don't have access to a Windows box.
1. `Get-Command *STRING*` - trying to find a command and only know part of the name? Use this.
2. `Get-Help COMMAND` - get a man page basically. Add `-examples` to the end to go straight to how to use it.

### Resources

I used the following for a lot of this:

1. [Unix Person's Guide to Powershell][unix-persons-guide-to-powershell]

### Bash -> pwsh

| Bash <img width="800px"/> | Powershell | Notes |
| --- | --- | --- |
| `env`/`set` | - `Get-ChildItem Env:`<BR>`-get-variable` | The first is for Windows-level vars, the second for PowerShell-level variables |
| `find . -name '*.md'` | `dir *.md -recurse | Select FullName` | I've been playing with this and getting weird results if I try to use `-Include`/`-Exclude` | 
| `for n in One Two Three`<BR>`do`<BR>`  echo $n`<BR>`done` | `foreach ($n in ("one", "two", "three")) {write-output $n}` | |
| `grep` | `Select-String` | This acts "weird" when piped to from a command, like `get-alias | select-string ls` will return only `ls` rather than the whole line (so like `grep -o` but using it with file output |
| `head` | `Get-Content file.txt \| select-object -first 10` | |
| `history` | `Get-History` | History doesn't persist across sessions unless you do work to make it do so. |
| `hostname` | - `hostname`<BR>- `Get-WmiObject -class win32_operatingsystem \| select __SERVER` | `Get-WmiObject` wasn't on my `pwsh-preview` in Ubuntu 26.04 |
| `[-f FILENAME]` | `Test-Path FILENAME` | `Test-Path` returns `True`/`False` |
| `kill` | `Stop-Process` | |
| `ls` | - `Get-ChildItem`<BR>- `dir`<BR>- `gci` | Should be aliased already |
| `ps -ef \| grep ssh` | `get-process *ssh*` | Roughly equivalent, but when running the latter in ubuntu powershell, due to lack of full command line, a few were missing (Ex: "vagrant ssh" didn't show). |



<!-- Links -->
[pwsh-linux]: https://learn.microsoft.com/en-us/powershell/scripting/install/linux-overview?view=powershell-7.6
[unix-persons-guide-to-powershell]: https://github.com/devops-collective-inc/unix-persons-guide-to-powershell