Welcome to the GraphicalGo wiki!

wsl 

sudo add-apt-repository ppa:longsleep/golang-backports

sudo apt update

sudo apt install golang-go


GUI package:
Windows 
https://github.com/brechtsanders/winlibs_mingw/releases/tag/12.1.0-14.0.4-10.0.0-ucrt-r2

Linux 
## sudo apt install libx11-dev libxcursor-dev libxrandr-dev libxinerama-dev libxi-dev libglx-dev libgl1-mesa-dev libxxf86vm-dev


sudo rm -rf /usr/local/go
wget https://dl.google.com/go/go1.18.3.linux-amd64.tar.gz
sudo tar -C /usr/local -zxvf go1.18.3.linux-amd64.tar.gz

wget https://dl.google.com/go/go1.18.3.linux-amd64.tar.gz
sudo tar -C /usr/local -zxvf go1.18.3.linux-amd64.tar.gz
mkdir -p ~/go/{bin,pkg,src}
# The following assume that your shell is bash
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export GOROOT=/usr/local/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin:$GOROOT/bin' >> ~/.bashrc
echo 'export GO111MODULE=auto' >> ~/.bashrc
source ~/.bashrc


https://github.com/fyne-io/fyne
go get fyne.io/fyne/v2
fyne.io/fyne/v2/cmd/fyne_settings