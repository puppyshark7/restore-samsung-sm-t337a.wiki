# Bypassing Samsung Account

1. Reboot the device to get back to the language selection screen.
2. Hold two fingers on the screen until you get to the tutorial.
3. Click exit to select it, then double click to exit the tutorial.
4. Make a large L starting at the top-left corner of the tablet and finishing at the bottom right at the tablet to open up the TalkBack menu.
5. Click on Text-to-Speech settings in the lower-right corner, which opens the main settings.
6. Make another L in the same way, this time clicking Pause Feedback in the upper-left corner, then click OK to disable TalkBack.
7. In settings, scroll down to system, then find and click on Build Number until it says "You are a developer!" at the bottom of the screen.
8. In the setting categories, open developer options, then find and toggle USB debugging on.
9. On your PC, go to the ADB folder and go to File, Open in Windows Powershell.
10. Connect the device to the PC.
11. Type ./adb devices in the terminal to start ADB.
12. Allow USB debugging on the device.
13. On the computer, type the following commands:
    ./adb shell
    pm hide com.osp.app.signin
    pm hide com.sec.android.SecSetupWizard
14. Reboot the device, and you won't have to sign in with Samsung.

NOTE: This is a temporary procedure and blocks you from using a samsung account, disabling reactivation lock, or factory resetting from settings.