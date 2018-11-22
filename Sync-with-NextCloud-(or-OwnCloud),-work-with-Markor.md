# Quick Guide

This is an wiki article written by Markor community member [@goldmanm (on GitHub)](https://github.com/gsantner/markor/issues/358#issuecomment-440898433), used applications include NextCloud v3.3.2, a filemanager and Markor v1.4.

-----------

To sync your Markor files using NextCloud, you will need a NextCloud app to sync with your NextCloud account. One app you can use is NextCloud available on [F-Droid](https://f-droid.org/app/com.nextcloud.client) or [Google Play](https://play.google.com/store/apps/details?id=com.nextcloud.client). Once you have the NextCloud app installed, you will need to log in with your NextCloud account.

The next step is to determine which directory your NextCloud files are synced to. In the NextCloud app menu, click on Settings. Note the path listed under Storage Path, since we will make this the directory where Markor saves your files. The default path is `\storage\emulated\0\Android\media\com.nextcloud.client`.

Now, if you want to use the same files currently in Markor, you will need to move the files. Your Markor files are stored by the directories described in the Markor menu -> Settings -> App-wide -> Save location. You can use a file manager app to move them from the specified directory in Markor to the directory which NextCloud syncs.

In the Markor menu, click on Settings and then App-wide. The app shows four directories and/or files under Save location. Click on whichever files you want to be synced to NextCloud. A window should pop-up where you can choose the new directory. Choose the path which you found in the NextCloud app followed by the folder of your NextCloud account.

To get NextCloud app to automatically sync, you will need to specify the files for offline use. Log into the NextCloud app, click on All files in the left menu, which should bring up the files stored in NextCloud. For Markor files you want to be automatically synced, click on the three dots to the right of the file name, and click 'Set as available online'. NextCloud should now sync the files automatically.
