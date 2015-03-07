Welcome to the Ubuntu wiki!

***


* DHCPを有効にして、eth0を起動
````
sudo dhclient eth0
sudo ip link set eth0 up
````

* Gnomeをインストール
````
sudo apt-get install xorg gnome-core gnome-system-tools gnome-app-install
````

* 再起動
````
sudo reboot
````

* Gnomeの文字化けを解消
````
sudo apt-get install langhage-pack-ja
sudo dpkg-reconfigure locales
sudo apt-get install fonts-takao-gothic language-selector-gnome ibus-mozc
````

* Dockerのインストール
````
curl -sSL https://get.docker.com/ubuntu/ | sudo sh
````

