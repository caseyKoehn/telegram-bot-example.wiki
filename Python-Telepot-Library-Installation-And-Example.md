### Terminal or Command Line
This tutorial is mostly using Linux terminal. Some commands will also work in Windows Command Prompt.
### Setting Up A Bot With The BotFather
If you have not yet set up a bot with the BotFather, please refer to [this page](https://blog.devgenius.io/how-to-set-up-your-telegram-bot-using-botfather-fd1896d68c02) for a very detailed setup explanation.
### Installing Python
This tutorial does not cover how to install python3. You will also need pip3. Please refer to [this page](https://realpython.com/installing-python/) for instructions.
### Installing Telepot
To install Telepot:
`pip3 install telepot`

### Running First Test Script
Navigate to a directory where you would like to store your script using `cd </root/documents/pythonscripts>` where `</root/documents/pythonscripts>` is the directory where you would like to work. You can use `ls` in any directory you are in to view the contents. When you are in your desired directory, run `nano <telepot-test>.py` where `<telepot-test>` is the file name you would like to use. The nano editor will open to a new file. Paste the code from [this file](https://github.com/caseyKoehn/telegram-bot-example/blob/main/telepot-test.py) into the editor and replace `<your_token_here>` with the token acquired from the Telegram BotFather. When you have completed those steps, hit Ctrl+X then Y then Enter. Then, make sure you are still in the directory your script is in, and run `python3 <telepot-test>.py` where `<telepot-test>` is the filename you used earlier when creating your script. It should began spitting out some information. Go to the username or link of the bot given to you by the BotFather, and tap start. You should get a message saying Hello! I am a bot! Then try sending the command /hello and you should receive Hello World! Now that we tested it, go back to your terminal. You should be able to see some information about the messages. There you go! You have now successfully created a Telegram Bot!
### Some Things You May Have Problems With
If you are using SSH on a server, or using terminal, when you close your session, the bot will also stop running. See my tutorial on [PM2](https://github.com/caseyKoehn/telegram-bot-example/wiki/PM2) for a solution to keep it running.