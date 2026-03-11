# Foo Scrobbler for Mac

## Installation Guide

Foo Scrobbler for Mac (foo_scrobbler_mac) is installed locally in foobar2000 for macOS by following the steps below.

First, open the settings panel from the menu bar: **foobar2000 → <span style="color:red;">[1]</span> Settings → <span style="color:red;">[2]</span> Components**, or press **Command + ,**. You will see the Components section.

![foobar2000 Components Pane](screenshots/screen01.png)

Next, click the plus <span style="color:red;">[3]</span> button (+) in the upper-right corner to open the file selection dialog. Locate the unzipped component package (for example from **foo_scrobbler_mac-1.0.5-bin.zip**) inside your **Downloads** folder or the directory where you extracted it.

Select the file named **foo_scrobbler_mac.fb2k-component** located inside the **foo_scrobbler_mac-1.0.5-bin** folder.

After clicking **Open**, a confirmation dialog will appear asking to restart foobar2000. Click <span style="color:red;">[4]</span> **OK**.

If macOS displays a security warning (this is uncommon), open **System Settings → Privacy & Security**, scroll to the Security section, and allow the component to load.

After foobar2000 restarts, return to the Components section. You should now see Foo Scrobbler listed among the installed components.

![Installed foo_scrobbler_mac Component](screenshots/screen04.png)

The component preferences can be found under:

**Preferences → Advanced → Tools → Foo Scrobbler**

More detailed configuration and technical documentation are available in the main wiki pages.

![foo_scrobbler_mac Preferences](screenshots/screen05.png)

To verify that the component loaded correctly, open the foobar2000 console window from the menu bar: **View → Console**. The console will show that Foo Scrobbler (foo_scrobbler_mac) is loaded and will display runtime logging output while scrobbling to Last.fm.

![foobar2000 Console Output](screenshots/screen06.png)

If you use antivirus or third-party security software, it may incorrectly flag the component. In this case, add an exception or temporarily disable the security software to allow the component to load.

Finally, authenticate with your Last.fm account using the menu entry:

**Playback → Last.fm → Authenticate**

[Last.fm Authentication Guide](https://github.com/zfoxer/foo_scrobbler_mac/wiki/LFM_Auth).

You are now ready to start scrobbling.