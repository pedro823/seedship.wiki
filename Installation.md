### Installation instructions for Linux ###

1. Make sure python 3.5 (or more) is installed.  

**Ubuntu 16.04 and beyond, Debian 8 and beyond, and some other distributions come with python3 preinstalled**.
If you're unsure whether it is installed or not, open up a terminal (by using Ctrl+Alt+T, or typing terminal in the app search) and type
```bash
python3 -V
``` 
   (the V is uppercase).  
   Pressing enter, the output should be something like this: ```Python 3.6.5```. If this number is under 3.5, try updating it through your packet manager.  
   On Ubuntu, Debian, Elementary and alikes:
```bash
sudo apt-get update
sudo apt-get -y upgrade
```


2. Clone or download the folder.  

If you have git installed (check by running `git --version`), this is very simple. Just run this command:
```bash
git clone git@github.com:pedro823/seedship.git
```