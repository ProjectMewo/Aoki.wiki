# Running the build script
You might see 2 build files in the current directory.

Depending on your system (and assuming you followed the previous page's guide), run the respective build file. If something throws, read the error it gives and try to debug it; otherwise follow the manual guide below this section.

> [!CAUTION]
> If you have edited the code, the reason might be *you edited the code*. The terminal is your best friend, in that case. 

If you believe it's my fault, or if things go extreme, give me a yell on the issues page.

# Start the app
A new terminal should be open. It should look like this:

<img src=https://i.imgur.com/a0MaNWA.png>

At the `Forwarding` field is your URL for local development. Because this is a web application (hence the Cloudflare Workers), you'll want to go to [Discord Developers Portal](https://discord.com/developers/applications) and select your application.

In the `General Information` tab, scroll down a little, you should see this field:

<img src=https://i.imgur.com/FmLxRUm.png>

You'll be putting that URL from the `Forwarding` field to this modal. Now you should be able to understand why you can't use `localhost:8787` to work locally.

Hit `Save changes`, and wait for Discord to approve your URL. If the terminal says `401 Unauthorized` twice, it is most likely because the information passed in the secret files are not consistent with your application.

If you see one `200 OK` and one `401 Unauthorized`, it means Discord approved the changes. 

> [!IMPORTANT]
> Discord will occasionally send out `401`s to verify that your application is still working correctly. Source info of that can be found [here](https://discord.com/developers/docs/interactions/overview#preparing-for-interactions).

# Manual setup
Okay, automated doesn't work for you, for some reason.

This is the place you're redirected to, after a bunch of debugging fails. You decided to set this up by hand.

> [!CAUTION]
> Again, make sure you have followed previous setup guides correctly. Those are what you need to run this, without any of them, Neko will not run.



