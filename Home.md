# About

[Ketarin](https://ketarin.org/) allows you to keep your packages up to date. Not every vendor releases their applications using one or more online repositories so Ketarin provides the ability to monitor changes to their website, GitHub or third-party release platform in order to document changes and download the current version and optionally install the update. You can collect information from multiple pages (version, changelog, language, bit-type and so on) to ensure you're downloading the correct application. For some vendors it's as simple as pointing it to the right site, for others you may need to get your hands dirty. This [Wiki](https://github.com/canneverbe/Ketarin/wiki) and the [Forum](https://ketarin.org/forum/) can assist you in making it work for you. For questions with specific apps, please use the [Forum](https://ketarin.org/forum/).

# New features

Ketarin 1.5 introduces a number of new features to make your life easier (or more geeky if you prefer):
* **Setup functionality**: Allows you to batch install or update existing applications on any computer with a couple of clicks. It does all what [InstallPad](http://installpad.philisoft.com/) can do, just in a more flexible way.
* **Dual scripting engine**: Add custom behaviours to your applications with both Batch and C# scripts.
* **Snippets** allow you to re-use often used scripts.
* **Custom user agents** for downloading applications - some websites may require certain user agents in order to download.
* Ketarin internally stores relative paths to files, so that changes of drive letters (USB sticks) will not cause Ketarin to forget where the files are located.
* As of 1.8.5: Support for PowerShell scripts and recursive global variables.


# How Ketarin can help you

Ketarin is a small application which automatically **updates** and optionally **installs** setup packages. As opposed to other tools, Ketarin is not meant to keep your system up-to-date (like a package manager), but rather to maintain a compilation of all important setup packages which can then be burned to disc or put on a USB stick.
* [[Basics]]
* [[Interface customisation]]
* [[Special variables]]
* [[Functions]]
* [[Commands and Scripting]]
* [[Troubleshooting downloads]]
* [[Setup instructions]]
* [[Command line arguments]]
* [[Templates]]
* [[Portability]]

## Further reading
* [Ketarin Tutorial (Italian) by MegaLab.it](http://www.megalab.it/4144)
* [Ketarin Tutorial (English) by deranjer](http://aproductivelife.blogspot.com/2010/03/using-ketarin-to-automatically-update.html)
