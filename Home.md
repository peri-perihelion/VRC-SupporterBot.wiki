Welcome to the VRC-SupporterBot wiki!

This page is going to focus on explaining the project, so if your only interested in setup, you can skip ahed to [here](https://github.com/peri-perihelion/VRC-SupporterBot/wiki/Setup)!

## Who is this for?
**This project is for people who are making VRChat worlds, and want to display a list of their supporters somewhere within them.**

You don't specifically have to use Ko-fi or Patreon, the only requirement is that you have a Discord server with supporters in it. Ideally, you'd also automatically add and remove supporter roles using a different Discord bot, like the official Patreon and Ko-fi ones.

## What does it do?
**This project automates the process of displaying a supporter list as much as possible.**

Typically, you would manually update the world each time your supporters changed. This is extremely tedious however, and is only exasperated by larger world sizes and large supporter lists. Depending on both of these, you could be spending upwards of 30 minutes waiting for Unity to load and upload, *just to change text*.

Instead, this project simplifies it down into just one action, without requiring you to pay for any services. The tradeoff is of course set up time, as it needs *an entire wiki*, but if you'll let me toot my own horn, I think setting it up once is a lot easier than the alternative.

## How does it do it?
**With a Discord Bot, the Github API, and a short Udon script in your world.**

Within the programs settings, you'll provide it with a Discord Bot Token, a Github Gist API key, and a list of supporter tiers (with their respective Discord Role IDs).

When you open the program, it hosts a Discord bot, just long enough to fetch everyone with a supporter username. It then uses the Github Gist API to upload it to a hidden (but still publicly accessible) url. The supporter list only updates *when you open the program*. There's no background services, and nothing fancy going on. You just open it, and it does it, and closes a few seconds later.

When someone joins your world, they'll download the Gist from its URL, and display all the text within. This means that as the Gist updates, the text downloaded updates, allowing you to keep a constantly updated supporter list without updating the world each time.

If you want to know more about how it works, I implore you to check the code for yourself! That's half the point of making it open source, after all.

## Why does it work this way?
**Because VRChat has no official Patreon integration, and the Patreon API is not free.**

Within Udon, VRChat provides us absolutely **zero** ways to access the Patreon API. Its also unlikely that this will ever change, as the VRChat Creator Marketplace was created specifically to try and replace external support sites like Patreon. Additionally, VRChat only allows you to download text from a few [trusted websites](https://creators.vrchat.com/worlds/udon/string-loading/#trusted-urls). Gist is the only free trusted website that allows us to update text using an API, while still providing a perma-link to it.

On the Patreon side of things, in order to create a new API application, you need to provide an OAuth2 URI. As far as I can tell, this means I'll need to host a website specifically for OAuth verification, which very much isn't free.

Ko-fi isn't much better, as they actually [don't have an API](https://help.ko-fi.com/hc/en-us/articles/360004162298-Does-Ko-fi-have-an-API-or-webhook). There are webhooks, but these are essentially notifications. There's no way to ask it for every supporter, it just lets you know when someone new subscribes.