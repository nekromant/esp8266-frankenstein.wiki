Installation on fresh Ubuntu:
#Frankenstein firmware compilation Ubuntu
#1. Walk around a bunch of rakes
different pieces of toolchain require different dependecies 

     sudo apt-get install build-essential git flex bison gperf libtool libtool-bin texinfo libncurses5-dev ncurses-dev unrar autoconf automake gawk libexpat-dev python sed

#2.kconfig-frontends
     cd ~/
     wget http://ymorin.is-a-geek.org/download/kconfig-frontends/kconfig-frontends-3.12.0.0.tar.bz2
     tar -xf ./kconfig-frontends-3.12.0.0.tar.bz2
     cd kconfig-frontends-3.12.0.0
     ./bootstrap
     ./configure --prefix=/usr
     make 
     sudo make install
     cd ..

#3. sdk latest version
Please make sure that the machine you use to build the toolchain has at least
1G free RAM+swap (or more, which will speed up the build).

     git clone https://github.com/pfalcon/esp-open-sdk.git
     cd esp-open-sdk
     make STANDALONE=y	
     cd ..

#4. antares experimental branch

     cd ~/
     wget https://github.com/nekromant/antares/archive/experimental.zip
     unzip ./experimental.zip
     mv ./antares-experimental ~/.antares
     cd ~/.antares/bootstrap
     sudo make install
     echo "export ANTARES_INSTALL_DIR=~/.antares" >> ~/.bashrc
     aproj update


#5. Frankensein

     cd ~/
     git clone https://github.com/nekromant/esp8266-frankenstein.git
     cd esp8266-frankenstein
     ln -sf ~/.antares antares
     mkdir images
     make
     make
     make build

#6. all in one 

     sudo apt-get install build-essential git flex bison gperf libtool libtool-bin texinfo libncurses5-dev ncurses-dev unrar autoconf automake gawk libexpat-dev python sed
     cd ~/
     wget http://ymorin.is-a-geek.org/download/kconfig-frontends/kconfig-frontends-3.12.0.0.tar.bz2
     tar -xf ./kconfig-frontends-3.12.0.0.tar.bz2
     cd kconfig-frontends-3.12.0.0 ./bootstrap
     ./configure --prefix=/usr
     make
     sudo make install
     cd ..
     git clone https://github.com/pfalcon/esp-open-sdk.git
     cd esp-open-sdk
     make STANDALONE=y
     cd ~/
     wget https://github.com/nekromant/antares/archive/experimental.zip
     unzip ./experimental.zip
     mv ./antares-experimental ~/.antares
     cd ~/.antares/bootstrap
     sudo make install
     aproj update
     echo "export ANTARES_INSTALL_DIR=~/.antares" >> ~/.bashrc
     cd ~/
     git clone https://github.com/nekromant/esp8266-frankenstein.git
     cd esp8266-frankenstein
     ln -sf ~/.antares antares
     mkdir images
     make
     make
     make build
