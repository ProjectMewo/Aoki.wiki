# Filling in data
First, you might want to clone this repository. You can either work from a Codespace, GitLab or your own machine - anything works.

To clone this repo, simply run:
```bash
$ git clone https://github.com/NekoOfficial/Neko.cf.git
```
To work on a Codespace, there's a green dropdown menu already filled with options right at the [homepage](https://github.com/NekoOfficial/Neko.cf), give it a check.

> [!TIP]
> Save your changes often. This is a golden lesson.

If you cloned the repo, navigate to that folder from a terminal.
```bash
$ cd /path/to/your/Neko.cf
```

Now are the important tasks.

## `example.dev.vars` file
The content (as of today, `4/15/2024`) of this file is as follows:
```
TOKEN: "your Discord bot token here"
OSU_KEY: "your osu!v1 API key"
OSU_AUTH: "your osu!v2 OAuth key"
DBL_TOKEN: "your Discord Bot List token - make a mock if none"
GEMINI_KEY: "your Google Gemini AI key"
APPID: "your Discord bot's Application ID"
PUBKEY: "your Discord bot's Public key"
RAPID_KEY: "your Rapid API key"
```
You need to fill in **all** of these fields. I will implement mocks later with end-users in mind, but for now, you have to fill in all of these.
- `TOKEN`, `APPID` and `PUBKEY` are all in the [Discord Developer Portal](https://discord.com/developers/applications). Select your application, and they'll be at the General Information panel.
- `OSU_KEY` and `OSU_AUTH` are your [osu!API v1 and osu!API OAuth (or so-called v2)](https://osu.ppy.sh/p/api) key. You should just delete the entire osu! command entry in `import.js` if you're not bothered.
- Other keys are self-explanatory. Everything are free to use, nothing requires payment (I get you, I'm also a poor developer.)

## `wrangler.example.toml` file
I'm talking about the content of the file from `4/15/2024`.
> [!IMPORTANT]
> Information passing that date might not be updated, so be aware of what you'll need to change!

This line:
```
name = "[the name of your Cloudflare Worker]"
```
is not a name you will give yourself. You must create a Worker from the [Cloudflare Dashboard](https://dash.cloudflare.com/): Navigate to `Workers and Pages` and click `Create Application`.

All the information you filled in upon creating a Worker must be reflected in this file. For instance, `name` must be your defined Worker name, `vars` should match your production needs (following the above structure of `example.dev.vars`.)

For example, if I have a Worker named `neko-testing`, and I want to use the same variables as `example.dev.vars`, with my D1 Database named `neko-testing-d1` (you can read more about how to set up a D1 Database [here](https://developers.cloudflare.com/d1/get-started/)), the file will look like this:
```
name = "neko-testing"
main = "./dist/main.js"
compatibility_date = "2023-10-22"
node_compat = true

[[d1_databases]]
binding = "database"
database_name = "neko-testing-d1"
database_id = "aBcdE-12345-fgHik-67890-lmnOp"

[triggers]
crons = ["0 */6 * * *", "0 */1 * * *"]

[vars]
TOKEN = "your Discord bot token here"
OSU_KEY = "your osu!v1 API key"
OSU_AUTH = "your osu!v2 OAuth key"
DBL_TOKEN = "your Discord Bot List token - make a mock if none"
GEMINI_KEY = "your Google Gemini AI key"
APPID = "your Discord bot's Application ID"
PUBKEY = "your Discord bot's Public key"
RAPID_KEY = "your Rapid API key"
```
That should conclude the editing process.

> [!CAUTION]
> Remove `example` from those two files' names!

# Preparing for automated setup
You might want to login with `wrangler login` first to avoid any hiccups from the setup file. It will open a webpage for you to authenticate with Cloudflare.

Now, **Linux users** have to open the file `setup`. You might see something like this:
```bash
# Edit this line if your terminal is not GNOME-based
gnome-terminal -- ngrok http 8787
```
Please check your distribution and terminal command by a gentle Google, and make sure to edit that line accordingly.

Windows users don't have to do anything else. Move to the next page.