# Install Conky
In Terminal

sudo apt install conky-all -y

# Install LM-Sensors
In Terminal

sudo apt install lmsensors -y

# Install Font Awesome

* Goto https://fontawesome.com/
* On the Top Menu Select Start
* Scroll past Sign Up to the  "Other Ways to Use" section click Download
* In the 6.x.x For The Desktop section Select Free For Desktop 
* After Download Finishes - Extract Archive.
* Open Folder, Open /fontawesome-free-6.x.x-desktop/otfs/   folder
* Install all 3 font sets (in ZorinOS you should be able to open them and click Install in the top bar)

# Pull Conky Config

Open Terminal

cd ~

git clone https://github.com/seanhinkley81/Conky-ZorinOS .conky

# Create Autorun File
In terminal 

cat >> conky.sh
> #!/bin/bash

> wait 10 & conky -c ~/.conky/conky.conf

> <CTRL+C>

chmod u+x conky.sh

#  Setup Auto Launch
Zorin Application Menu

Settings > Start Up Applications

ADD

Name: Conky

Command: /home/%uname%/conky.sh //Replace %uname% with your username

Comment: Conky



