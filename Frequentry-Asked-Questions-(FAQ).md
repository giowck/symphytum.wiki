# Symphytum FAQ
This article covers the most common and frequently asked questions about Symphytum.

* [General](#general)
    * [Where does Symphytum save my files and databases?](#where-does-symphytum-save-my-files-and-databases)

## General
### Where does Symphytum save my files and databases?
Symphytum stores database entries into a file called `data.db` while binary files like images and documents are stored inside a `files`directory outside the database file.  
Depending on your operating system the following directories are used:  
* **Windows**: `C:\Users\USERNAME\AppData\Local\giowisys\symphytum`  
You can access this directory by entering  
`explorer %LOCALAPPDATA%\giowisys\symphytum` into the start menu search or into the address/location bar of Windows Explorer. Advance users can open `cmd.exe`and just paste the above command directly.
* **Windows portable**: `portable_data` directory which can be found inside the same directory containing the `symphytum.exe`.
* **macOS**: `~/Library/Application Support/giowisys/Symphytum/`, please see [this article from Macworld](https://www.macworld.com/article/2057221/how-to-view-the-library-folder-in-mavericks.html) about instructions to access the library folder under macOS.
* **Linux**: `~/.local/share/giowisys/Symphytum`
* **Linux Snap**: `~/snap/symphytum/current/.local/share/giowisys/Symphytum`