### Windows requires a few tweaks to make parity with the rest of our setup and development process on MacOS

_Accurate as of 11/28/2020 on Windows 10_

_Before you get started_: create an folder in root `C:\` to organize all your env tools (known as `env` folder in this guide)

## Issue 1: A Proper Terminal

Windows Native Shell does not run in bash by default, and is very feature-poor.
Enter [Cmder](https://cmder.net/): which not only integrates Git for Windows well, but also adds a more familiar bash-based environment on the default `cmd.exe` process.

_NOTES:_

- as we are going to install our own instance of Git for Windows next, we can remove it from the `vendor` folder now found in the `env` folder.
- you will want to run this in `Administrator Mode` as much as possible to avoid UAC warnings.
- tweaks have been provided to allow default `cmd.exe` and `bash` to properly run our projects
  - `cmd.exe` tweaks located in `env\config\user_aliases.cmd` file
  - `bash` tweaks located in `User\<NTID>\.bashrc` file

## Issue 2: Git for Windows

Installation:

- Download latest [Git for Windows](https://gitforwindows.org/) and run the `*.exe`
- Set the Destination Location to the `env` folder
- (optional) recommend setting default editor to your IDE of choice.
- (optional) unless you're creating new repos often, this doesn't matter.
- Leave PATH environment option on `Git from the command line and also 3rd-party software`.
- Leave SSH executable option on `Use OpenSSH`. We use this for Cloud Foundry connections.
- Leave HTTPS transport option on `Use OpenSSL`.
- Set line ending conversion option to `Checkout as-is, commit as-is` to avoid causing large diffs.
- Leave the Terminal Emulator option to `MinTTY`.
- Leave the `git pull` behavior option to `default`.
- Leave the credential helper option to `Git Credential Manager Core`. We use SSH Keys anyway, so this doesn't matter.
- Make sure both `file system caching` and `symbolic links` are both `Enabled`.
- (optional) it's safe to leave the experimental console disabled
- Execute installation

Post-Installation:

- Delete the `git-for-windows` folder located within the `vendors` folder of the `env` folder.
- Follow the steps on the [Cmder Wiki](https://github.com/cmderdev/cmder#using-external-cygwinbabun-msys2-wsl-or-git-for-windows-sdk-with-cmder) to tie our Git for Windows installation into Cmder
- You may need to edit the launch command in the `Cmder Settings` to match the location of our Git for Windows installation.
  - Found under `Startup` > `Tasks`
  - Check both `{{bash::bash}}` and `{{bash::bash as Admin}}`
- Set the default Terminal console in `Startup` settings menu by changing `Specified named task` to `{bash::bash as Admin}`

## Issue 3: NVM isn't exactly the same on Windows

The original `nvm` was built using a language only used on Linux/MacOS-based systems. The developers created a brand-new project using GO as the build langauge with the intentions that this would one day take over for both projects. As of `nvm 1.1.7`, not all features have been migrated, but everything we need works or has a tweak included in this guide to work for our purposes.
_Noted Issues_:

- `nvm use/install` does not currently work without parameters

To install:

- Download latest release `nvm-setup.zip` of the `nvm-windows` [GitHub repo](https://github.com/coreybutler/nvm-windows/releases)
- Unzip and run the `*.exe` file.
- Set the Destination Location to the `env` folder
- Set the Node.js Symlink location to the `env` folder
- Execute installation

Post-Install:

- add the following line to `cmd.exe` alias tweaks file:

```bash
nvmCurrent = for /F "usebackq delims=" %A in (`type .nvmrc`) do nvm use %A
```

- add the following line to the `bash` alias tweaks file:

```bash
alias nvmCurrent="cat .nvmrc | xargs -0 nvm use $1"
```
