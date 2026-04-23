## Token
First, you'll need to create a [Github](https://github.com/) account if you don't already have one

Next, open the page to create a new [Fine-grained Personal Access Token](https://github.com/settings/personal-access-tokens/new)
- The name is unimportant
- The expiration date is up to you
  - Keep in mind that setting it to any date that expires will require you to update the token in the future.
- Repository access doesn't matter, since this program only uses Gists

Before you generate the token, scroll down, and give it Gist permission. <br>
![A screenshot of giving a token Gist permissions](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/github/permissions.png)
<br>*No other permissions are required or used by this program. Only Gists.*

Once you've created it, copy the token,<br>
![A screenshot of copying a personal access token](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/github/copying-token.png)

And place it in your `settings.toml`, like so:
```
[github]
token = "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"
```
*Don't remove the quotes, or the `github_pat_` part.*

## Gist (Optional)
By default, the program will automatically create its own Gist to use. **No further configuration is required beyond this point**. 

However, if you would like the program to use a specific Gist, then set the `gist_id` and `gist_name` to your desired Gist. You must have write access to a Gist in order for the program to use it.
