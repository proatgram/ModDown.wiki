# Getting the key
Before we do anything, we need to obtain an API key so that we can access and download files from the CurseForge database.
Go ahead and navigate to [CurseForge Core sign up page](https://console.curseforge.com/?#/signup), and you're going to need to create an account. Once you do, you should be on the main CurseForge Core homepage. To generate an API Key, navigate to the side panel on the left and click on API Keys. Now copy the text you see in the text box and save that for later.

# Saving the key
Skip this next step if you want to enter the API Key every time you want to download something (Please don't skip this). To save the key so that ModDown can access it again and again without asking you for it, you will want to run
```
ModDown -k [KEY] -s
```

Where [KEY] is the key that you copied earlier. This will save the API Key in ModDown's configuration files. If you are a normal user, this should be `~/.config/ModDown/` and if you are root, it should be `/etc/ModDown.d/`

# Updating the key
If you ever want to update the key that you inputed, then you would just run the same command as you did above, just with the new key, and it will prompt you if you want to reset the key that is already stored and store the new one.