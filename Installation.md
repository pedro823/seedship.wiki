### Installation instructions for Linux ###

1. Make sure python 3.5 (or more) is installed.  

**Ubuntu 16.04 and beyond, Debian 8 and beyond, and some other distributions come with python3 preinstalled**.
If you're unsure whether it is installed or not, open up a terminal (by using Ctrl+Alt+T, or typing terminal in the app search) and type
```bash
python3 -V
``` 
   (the V is uppercase).  
   Pressing enter, the output should be something like this: ```Python 3.6.5```. If this number is **under** 3.5, try updating it through your packet manager.  
   On Ubuntu, Debian, Elementary and alikes:
```bash
sudo apt update
sudo apt install python3
```

2. Make sure `npm` is installed.

On Ubuntu, Debian, Elementary and alikes:
```
sudo apt install npm
```
[Refer to the official website for installation on other OSs](https://www.npmjs.com/get-npm).

3. Clone or download the folder.  

If you have git installed (check by running `git --version`), this is very simple. Just run this command:
```bash
git clone git@github.com:pedro823/seedship.git
```

4. Inside the folder, run `npm install` on your terminal.

5. After that, run `npm start`.

6. It should give you two links: One to be used for the players' computer and one for you. Give your friends the first
link, open the second link. It should be working by now.