Welcome to the unofficial gogs.io Mac installation tutorial!

Here is the script:

```
mkdir -p ~/services
cd ~/services
wget http://gogs.dn.qbox.me/gogs_v0.6.0_darwin_amd64.zip
unzip gogs_v0.6.0_darwin_amd64.zip
rm -r gogs_v0.6.0_darwin_amd64.zip
mv gogs/ gogs-update/
git clone --branch=develop https://github.com/gogits/gogs.git
cp -pRv gogs-update/ gogs/
rm -r gogs-update
cd gogs
mkdir -p custom/conf
cp conf/app.ini custom/conf
chmod 777 ./gogs
```

If this helped you, feel free to star the repository to help spread the word about it!

## What does this script do?
This script will create a directory in your user home called ```services```. It will then download Gogs v0.6 and unzip it. Once done, it renames the folder ```gogs``` to be ```gogs-update```. The script will clone the latest development build of gogs. It will merge the two directories and delete the ```gogs-update``` directory. It then will make a directory in ```~/services/gogs``` called ```custom```. In this directory, there is another directory, ```conf```. It will then copy the sample config to the ```custom/conf``` folder. The script then will grant read, write, execute to the script ```gogs```.

To run the server, type: ```./gogs web```. Make sure you have configured the server!