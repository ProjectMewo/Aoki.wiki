# You must know these!
These are the knowledge you need to have in order to comprehend basically anything that I'm talking about on this page.
1. Developing with Node.js
2. Developing with Cloudflare Workers: _Setting up a project, knowing the interface you'll be working with_
3. Developing with Discord

# Okay, what do I need to actually run this?
Nothing much, in particular. It's a Discord bot, not an AI framework that requires you to have some sort of GPU or a specific type of hardware.

But make sure you have these all set. Instructions to set all of these up will be below.
- **Node.js** (at least v16, because `@discord.js/builders` will need newer methods)
- **ngrok** for local development
- **wrangler** CLI tool to work with Cloudflare-related things
- A **Discord Application** already set up
- ...and some patience.

This project will only use **4 Node.js packages**, total size after compiling is roughly `1MB` and after compression is `199KB`. Don't worry about [Cloudflare Workers' 1MB after compression](https://developers.cloudflare.com/workers/platform/limits/#worker-size) limit.

## Node.js setup
> [!IMPORTANT]
> Make sure you're working as an `Administrator` (on Windows), or `root` (on Linux.)
### Windows users
It's simple on Windows. There is a binary install file already present on the [Node.js official site](https://nodejs.org/download/release) (that URL will take you to the index of all versions, just pick one higher than `v16`), install it by following the instructions on the screen, then reopen your terminal if you have it open for the `PATH` to properly reload.

Check your installation by doing
```bash
$ node -v
```
### Linux users
It's a bit more complicated on Linux (because... of course.)
> [!CAUTION]
> I'll be assuming you use Ubuntu 20, as it is beginner-friendly. For other guides on other distributions, please give it a gentle Google.

Node.js on Ubuntu 20 is deprecated (it is version 10, which is like at least 4 years ago.) You'll have to use another mirror (in technical terms, *PPA*, that stands for *personal package archive*), to install a newer version of Node. We'll be using a PPA that is maintained by `NodeSource`.
> [!CAUTION]
> Make sure you have the privilege to use `sudo`!

First, navigate back to your `/home` directory:
```bash
$ cd ~
```
From there, do a simple `curl` command to retrieve the installation script. You can change the version from the URL if you wish, but make sure to have it greater than `v16`!
```bash
$ curl -sL https://deb.nodesource.com/setup_16.x -o /tmp/setup.sh
```
There'll be a file named `setup.sh` in your `/tmp` folder. Inspect the file if you want to see what it does (use `nano` for that), if you just want to make sure what is it doing.

Run the script, this time, with `sudo`:
```bash
$ sudo bash /tmp/setup.sh
```
The PPA has been added to your configuration. Simply install it:
```bash
$ sudo apt install nodejs
```
Then verify your installation
```bash
$ node -v
```

## ngrok
### What's `ngrok` for?
You might not want to always push your code to Cloudflare Workers all the time to debug, and it doesn't even have a terminal to log what you want to debug things. That's when `ngrok` comes into play. It opens a public URL for the world (especially Discord) to know your project is there.

To install `ngrok`, [their official Download page](https://ngrok.com/download) has already provided instructions, so take a read there.

### Setup
> [!IMPORTANT]
> Make sure to create an account on their site and store your `Authorization Token` somewhere safe. You'll be using that to log in.

You'll need to use the CLI tool to log in. First, reload the window after you have it installed (for the `PATH` to update.)

Then, run this command:
```bash
$ ngrok config add-authtoken [paste your authtoken here]
```

Your key should be configured and you're good to go.

## `wrangler` CLI
### What the heck is `wrangler`?
You certainly want to push your code to Cloudflare or test your project locally (of course, that's what this is all about.) Wrangler helps you with that. It is developed by Cloudflare themselves, you don't have to worry; and it is relatively too useful for a single package: from pushing your code, testing your defined Cron schedules and opening a localhost address to locally develop while having an almost identical experience like on production itself, you certainly can't argue why so many things need to be installed.

In fact, you just need one command to install it. Simply do:
```bash
$ npm install -g wrangler
```
The `-g` flag is used to tell the installer "I'm installing this globally." You'll be able to use this command just by typing its name out. 
> [!CAUTION]
> Make sure you're running this with permissions to write, if you're on Linux.

To verify your installation, run:
```bash
$ wrangler
```

## Discord Application
Got a bot set up? Skip this section, move to the next page.

Not yet? You can give [this official Discord guide](https://discord.com/developers/docs/quick-start/getting-started) a read.

> [!CAUTION]
> **Only proceed Step 1 of the guide.** Other steps are irrelevant for this guide.

Now that you have everything properly set up, move to the next page.