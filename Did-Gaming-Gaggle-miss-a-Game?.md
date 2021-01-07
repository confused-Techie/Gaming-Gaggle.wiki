Did you complete a game scan that ran without any errors but wasn't able to find your game? There's a few things to take a look at.

Is the game listed as a <a href="https://github.com/confused-Techie/Gaming-Gaggle/wiki/Supported-Games">Supported Game?</a> Keep in mind any game downloaded from Steam should be supported right out of the box.
* If it isn't then support still need to be added. But don't worry you can <a href="https://github.com/confused-Techie/Gaming-Gaggle/wiki/Did-Gaming-Gaggle-miss-a-Game%3F/#my-game-isnt-a-supported-game-yet">help</a> make that happen quickly.
* If it is and Gaming Gaggle still isn't finding it keep reading below.

## Gaming Gaggle isn't able to find a Supported Game

1. A limitation of Gaming Gaggle is that it will only scan 5 hops down in the filesystem from whatever storage device/folder you added. So if the games ```.exe``` is more than 5 folders deep Gaming Gaggle won't find it normally. What can be done is to add the parent folder of the game to Gaming Gaggle instead so it fits in the 5 hop limit.

2. If the above isn't the case there may be some file system issues affecting this. But most issues should be displayed as an error on screen. If not click ```View > Toggle Developer Tools > Console``` and look through Gaming Gaggles output to see if any errors are being displayed there. Additionally any games found will be listed there under their <i>unique_id</i> once found and their <i>friendly_name</i> once identified. This could help to see if Gaming Gaggle is finding the game at all.

3. If the above still hasn't resolved the issue it may be time to post an <a href="https://github.com/confused-Techie/Gaming-Gaggle/issues">issue</a> to GitHub.

## My Game isn't a Supported Game Yet

If your game isn't a supported game just yet you can help get it supported faster.

Firstly you'll want to make the request by posting an <a href="https://github.com/confused-Techie/Gaming-Gaggle/issues">issue</a> to GitHub under the "new game request" tag.

Next we need to get the data that allows the game to be found by Gaming Gaggle. In your file explorer find the ```.exe``` of the Unsupported Game. In the address bar of Explorer type in ```powershell```, which will open PowerShell in the current directory.
Then type in the following:

```ls ../../..; ls ../..; ls ../; ls```

This will output the current folders files as well as those 3 hops up from the current folder. And this should be enough to let Gaming Gaggle Identify the game in the future. 
Finally we have the information needed to submit the issue following the below template. 
> Game: [Your Unsupported Games Title]<br>
> Exe: [Your Unsupported Games Executable file]<br>
> Location: [The output of the above command copy & pasted here]<br>

While this will be enough to submit the issue and help get the game added, if you'd like to help as much as possible and get the game added as quickly as possible there are a few more things you could add.

> Description: [A short description of the game, preferably from the owners website.] <br>
> Image: [A link to a nice cover image for the game, again preferably from the owners website. ]<br>
> Launch: [If possible this is a command to launch the game. Which can generally be found in the ```Target``` field of the games Desktop Shortcut Properties.]

And from there you can submit the New Game request to get your Game Added.