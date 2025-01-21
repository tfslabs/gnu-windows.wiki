# Installing GNU Windows binaries

> :warning: Note
>
> For the Python 3, CMake, and Git packages, we won't support it. However, it is recommended to download the binaries to put it into the GNU Windows path as the extension.

## Downloading & installing the base package

> You can download base packages [here](https://github.com/tfslabs/gnu-windows/releases).

After you download the base package, extract it. Note that your folder path should not include spaces, numbers, or non-[ASCII](https://en.wikipedia.org/wiki/ASCII) characters.

Once it is done, try `SystemPropertiesAdvanced.exe` and go to **Environment Variables** to edit the `PATH`.

### Install GNU Windows on the current user only (Recommended)

From the **Environment Variables**, try adding the `Path` user variable. Note that the path should include `bin` as the binary path.

<p align="center">
<img src="https://github.com/user-attachments/assets/4f79ef6c-6ad2-4d2a-a118-df4d1156c17d" />
</p>

### Install GNU Windows on system-wide

From the **Environment Variables**, try adding the `Path` system variable. Note that the path should include `bin` as the binary path.

<p align="center">
<img src="https://github.com/user-attachments/assets/e40d69ad-346b-42d4-ba38-d1f00279e7c5" />
</p>

## Installing the extensions

Extensions for GNU Windows can be found on [TheFlightSims Labs](https://github.com/orgs/tfslabs/repositories?q=gnu-windows)

Once you have selected your extension, read the requirements (usually at the end of the `README.md`) and download both the prerequisite package and the extension itself. Extract it directly into the GNU Windows, where the `bin` folder should write into the folder `bin` of GNU Windows, as same for the rest.



