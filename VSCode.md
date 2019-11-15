# **Install VSCode Linux**
**Ubuntu and flavors**<br>
`sudo apt install snapd`<br>
`snap install code --classic`<br><br>
**ArchLinux**<br>
`git clone https://aur.archlinux.org/snapd.git`<br>
`cd snapd`<br>
`makepkg -si`<br><br>
**Boot Enable**<br>
`sudo systemctl enable --now snapd.socket`<br>
`sudo ln -s /var/lib/snapd/snap /snap`<br><br>
**Install VSCode**<br>
`snap install code --classic` <br><br>
**if it goes wrong, try the last line again** <br>

