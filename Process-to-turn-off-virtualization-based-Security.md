# VMware PlayerとDevice/Credential Guardには互換性がありません 場合の対処

**Process to turn off virtualization-based Secu
rity:**
Below steps can be followed to turn off virtualization-based Security for Windows 10 Home & Pro:
For Microsoft Windows 10 Pro & above:
1. Edit group policy (gpedit)
2. Go to Local Computer Policy > Computer Configuration > Administrative Templates > System
3. Double Click on Device Guard on the right hand side to open.
4. Double Click on "Turn On Virtualization Security" to open a new window
5. It would be "Not Configured", Select "Disable" and click "Ok"
6. Close the Group Policy Editor.


https://www.wareko.jp/blog/vmware-player-and-device-credential-guard-are-incompatible-solutions#toc4
https://www.youtube.com/watch?v=bmwyN6oiUU8