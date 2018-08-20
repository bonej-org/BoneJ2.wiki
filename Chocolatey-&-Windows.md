NB This guide is only for Windows

Before installing any other development tools, I recommend installing [Chocolatey](https://chocolatey.org/). It makes installing and updating Java and Maven much easier. To get Chocolatey:
* Open command line in [administrator mode](https://www.howtogeek.com/194041/how-to-open-the-command-prompt-as-administrator-in-windows-8.1/)
* Copy-paste the command: 
> @powershell -NoProfile -ExecutionPolicy unrestricted -Command "(iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))) >$null 2>&1" && SET PATH="%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

_NB These instructions have been tested for Windows 8.1 and 10_