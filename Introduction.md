# Background information
### How was this project founded?
I started writing Discord bots 4 years ago. Back then, everything was behind a free server (of course, when you're using something for free, especially the "Free Plan" or "Free Trial" button of big tech companies - you are the product), because Discord bot development was only available through a Gateway - your usual `discord.js` library was doing that for you.

Discord released Interactions about 2-3 years ago, I was indeed adapting Neko to use slash commands when I heard about this being an option; because of that sleeky "No More Checking Arguments Yourself!" and "No More Prefix Management!" (although having custom prefixes is great and I was implementing a lot around it.) Running it through a Gateway is fine, and is still the traditional way to host bots until now; but the demand for a consistent and long-standing hosting place started to creep in by time and got on my nerves after 2 years of searching the entire Internet.

During the most inactive times Neko received no major updates and no bug fixes, as it was still lacking functions. Music had to be taken down due to server limitations. Anime commands had to be shortened and simplified to work with API changes, lazily, although being the core of the bot. It seemed to go downfall from there, until I found out on Discord Developers that you can [just make it serverless](https://discord.com/developers/docs/quick-start/getting-started).

Rewriting the entire thing wasn't easy in that state, however.

### What did it take to rewrite everything?

Writing a Discord bot to make it utilize Interactions in a Discord-approved way (linked just above) **and** open-sourcing it is no easy challenge. I have a passion for open-source, so that part was the easy part. Writing it however... is not quite an easy challenge.

Because Discord mentioned the use of Cloudflare Workers, I checked them out, and indeed it is the only option usable for the intended scale of Neko. 3 seconds time window to initially respond to an interaction is not something that other servers can do, except Workers, which use **V8 Isolate**. You can read more about it on https://workers.cloudflare.dev.

`discord.js` does not officially support `http` bots - or more like, they only provide you with typings in `@discordjs/core/http-only`. This yields the need for a package, as I'm not doing this from scratch. I first stumbled upon [`slash-create`](https://github.com/Snazzah/slash-create), but it had some compiling issues to use with Cloudflare Workers. [`yor.ts`](https://github.com/OreOreki/yor.ts) serves well for the time being, but with some hiccups that I have to work around them.

> [!IMPORTANT]
> I'm currently using [`yor.ts`](https://github.com/OreOreki/yor.ts), but that package is now **archived** and will not receive updates. I'm trying my best to try to circumvent this by migrating to another library.

Everything was rewritten to the new standards - it was all experiences all along - bug fixes, new commands, almost every single job you can think of, I did all of that for the span of 2-4 months. It was integrating a lot more things, because JS is a flexible language after all, so it could grow as one of the serverless bots with 60+ features feature-wise. More will *of course* be added and found, just wait for it.

That took a lot of time and testing again and again, that's it.

# What do I need to know before starting... for real?
Probably reading comprehension, that's it. I hate writing documents, but I had to, for archiving purposes. All sections here will be explained purely on experiences - there might be wrong takes because I didn't dig far enough, or there might be false information, all those sort of things, you have to expect that. I'm a self-taught dev who's still a student (high-school student, to be exact), don't expect everything to be military-grade, please!

> [!IMPORTANT]
> You need to at least have some Node.js knowledge beforehand, as this project is not spoonfeeding you.

Got it? Move to the next page, everything starts there.