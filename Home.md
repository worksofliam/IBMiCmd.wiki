![](http://i.imgur.com/SOYrw4B.png)

***

IBMiCmd is a suite of ILE tools for Notepad++. It's a free plugin for Windows that allows developers to work with their IBM i and write modern C, C++ and RPG (as well as CL, COBOL and any other ILE language). IBMiCmd uses the GPL licence. You are able to use it personally or internally at your own business.

# Why IBMiCmd? 💁 

* **It's fast**. The goal for IBMiCmd is speed and reliability. Modern development means quick compiles, no program stutter and no CPU hogging.

* **Agnostic**. We support development with any ILE language, be it CL, RPG, COBOL, C, C++ - we provide the ability to code in it all. Error listing and syntax highlighting is available for all ILE languages other than CL.

* **Easy UI**. While providing rich functionality, we also provide a nice, user-friendly UI. Even your kids could use it.

* **Free**. One of the main purposes of IBMiCmd is that it's the free and open-source option. We are open to PRs too!

# Getting started 😎 

* Look at the [functionality available](Functionality)
* Check out some [demo videos](https://www.youtube.com/playlist?list=PLNl31cqBafCqFlLRghzBPmndbztJnqKU9)
* See the [available releases](https://github.com/WorksOfBarry/IBMiCmd/releases) and read [how to install](Installation)

![](http://i.imgur.com/ZKPVWno.png)

## Prerequisites

* At least .NET Framework 4.6.1 - [download the latest version here](https://www.microsoft.com/net/download/framework).
* C, C++ and COBOL highlighting is available in Notepad++ by default. **To add free-format RPG and CL highlighting**, you will need to manually add the syntax highlighting which can be found in [this repository](https://github.com/WorksOfLiam/Notepad-RPG).
* For an IFS listing, a plugin named NppFTP is required. It is usually shipped with Notepad++, but if you don't have it: you can find it in the plugin manager within Notepad++. The connection you setup within NppFTP is separate from the connection(s) you setup for IBMiCmd - make sure that both system connections and the same. When you have this plugin installed, you should configure a connection to the system you will develop on and also set the Transfer Mode to 'ASCII'. As of IBMiCmd 1.4, we provide the ability to open source members and also save source members. As of IBMiCmd 1.5.2, it is not possible to see a list of members.