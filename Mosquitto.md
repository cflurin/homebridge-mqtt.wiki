### Installation

First import the repository package signing key:
```sh
wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
sudo apt-key add mosquitto-repo.gpg.key
```
Then make the repository available to apt:
```sh
cd /etc/apt/sources.list.d/
```

```sh
sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list
```
 
Then update apt information:
```sh
sudo apt-get update
```
And discover what mosquitto packages are available:

```sh
apt-cache search mosquitto
````
Or just install:
```sh
sudo apt-get install mosquitto
```
