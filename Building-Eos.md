You can use Rider to edit Eos currently: https://www.jetbrains.com/rider/download/

A sample workspace.xml for the .ideas folder is here: 
[workspace.xml](https://github.com/user-attachments/files/34341804/workspace.xml)

This allows publishing contained builds (no separate DLLs).

Builds are done for Linux and Windows. You can publish a build for either using the IDE options, and will write the binaries to folders similar to eos-toolset/eos-edit/bin/Release/net10.0/linux-x64/publish/

eos-export has the same way to publish builds but end up in the eos-export folder.

<img width="900" height="1041" alt="image" src="https://github.com/user-attachments/assets/563c89d6-9c74-4dc2-aa7c-05281f892d18" /> 
<img width="424" height="364" alt="image" src="https://github.com/user-attachments/assets/a975e541-48e3-4dfa-a7fc-176e9f5e7f22" />

# Releases

Add a release with the zips generated from the above; no github actions presently.

# Notes on Dependencies

Don't update any NuGet packages, since the Avalonia framework often has breaking changes that are very unfun to fix.