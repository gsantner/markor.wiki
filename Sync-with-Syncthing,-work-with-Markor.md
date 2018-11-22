# Quick Guide

This is an wiki article written by the community member [@wmww (on GitHub)](https://github.com/gsantner/markor/issues/358#issuecomment-433652981), used applications are Syncthing (Android), Syncthing (Desktop) and Markor (Android).

-----------

Syncthing is a protocol to sync files between your devices, with implementations for various platforms. Unlike other (even open source) sync and backup solutions, it does not require complex server setup or dependence on 3rd parties. According to their [website](https://syncthing.net/):

> Syncthing replaces proprietary sync and cloud services with something open, trustworthy and decentralized. Your data is your data alone and you deserve to choose where it is stored, if it is shared with some third party and how it's transmitted over the Internet.

To start off, install Syncthing and set up a shared folder. More info on how to do that [here](https://docs.syncthing.net/intro/getting-started.html).

Then, all you need to do is tell Marker where to look for and save files:
* Go to your Notebook (close any open note and swipe to the left)
* Open the overflow menu (tap the three dots in the upper right)
* Go to `Settings` -> `App-wide` -> `Notebook`
* Navigate to and select your synced folder (The Syncthing app will tell you the path under the folder's name)



# Detailed Guide

This is an wiki article written by the community member [@tengucrow (on GitHub)](https://github.com/gsantner/markor/issues/358#issuecomment-427037466), used applications are Syncthing (Android), Syncthing (Desktop) and Markor (Android).

-----------

I use [Syncthing](https://syncthing.net/) - both on my desktop (Linux Debian) and on Android phone (Xiaomi Redmi 4x). Open source, privacy (my data doesn't get to the third party), etc.

I use both with local networks settings (syncing by local home wifi) since in the recent past I didn't have mobile internet, so I connect desktop (**firefly** at **192.168.1.4**) and phone (**redmi 4x new** at **192.168.1.6**).

I prefer keep separate folder for texts (`~/text` at desktop, and `~/text` aka `/storage/emulated/0/text` at phone), because syncthing sync little text files lightning fast - without having to wait for all other (big) files to be synchronized. 

For desktop linux I install syncthing by default repo (`sudo apt install syncthing`), start it and set it up via browser interface (http://127.0.0.1:8384/). I use "homebrew" selftuned Openbox install, so syncthing run at start via `~/.config/openbox/autostart.sh` (added there `(syncthing -no-browser) &`).

![screenshot_2018-10-04 firefly syncthing](https://user-images.githubusercontent.com/17335453/46480070-1fda8980-c7f9-11e8-979f-b94fbae77bcc.png)

![screenshot_2018-10-04 firefly syncthing3](https://user-images.githubusercontent.com/17335453/46480089-2bc64b80-c7f9-11e8-82bf-af4048b007f7.png)

![screenshot_2018-10-04 firefly syncthing 1](https://user-images.githubusercontent.com/17335453/46480106-31bc2c80-c7f9-11e8-9b94-8a0aa04e6b6f.png)


For android phone I get syncthing from [f-droid.org](https://f-droid.org/packages/com.nutomic.syncthingandroid/) and connect it with desktop.

![screenshot_2018-10-04-16-49-27-091_com nutomic syncthingandroid___low](https://user-images.githubusercontent.com/17335453/46480863-c1aea600-c7fa-11e8-9f2c-cbd0fb7d25ef.png)

![screenshot_2018-10-04-16-49-42-403_com nutomic syncthingandroid__low](https://user-images.githubusercontent.com/17335453/46480882-cc693b00-c7fa-11e8-9b3d-8c9625ef8759.png)

![screenshot_2018-10-04-16-49-54-367_com nutomic syncthingandroid__low](https://user-images.githubusercontent.com/17335453/46480908-d723d000-c7fa-11e8-8572-1ef0f3d2817c.png)

![screenshot_2018-10-04-16-50-00-443_com nutomic syncthingandroid__low](https://user-images.githubusercontent.com/17335453/46480927-e145ce80-c7fa-11e8-88c6-c77f151c281a.png)



Rarely I may get version conflict, but syncthing keep both version of files (see at screenshot) and I just use vimdiff.

![2018-10-04_1708-1538662113_1920x1080_scrot](https://user-images.githubusercontent.com/17335453/46480046-0fc2aa00-c7f9-11e8-9ae7-f59fcb553481.png)

So far - 143 files inside `~/text` :)