## Unity Package
Download the Unity Package from the [releases](https://github.com/peri-perihelion/VRC-SupporterBot/releases/latest) page, and import it into your VRChat world.

You'll notice that this is just a very simple Udon script, attached to the parent of a TextMeshPro. I expand upon customization [here](https://github.com/peri-perihelion/VRC-SupporterBot/wiki/Customization), but note that this should work on literally any TextMeshPro. There's nothing special about this setup! In fact, the VRChat part of this program is the simplest.

## Gist URL
*Due to [reasons outside of my control](https://creators.vrchat.com/worlds/udon/external-urls/), this process can't be done done for you, as URLs aren't allowed to be edited in Udon.*

Getting your GistURL for the Udon script is not as straightforward as it might seem!

In order to keep the Udon script relatively simple, it doesn't do any processing on the text it downloads. It just displays the text. If you were to put in your URL unmodified, it would be displaying the entire Github Gist website! Unfortunately, VRChat also doesn't allow any redirects, so we cant just add `/raw` to the end of the URL and call it a day.

To start, you'll need to open [your Gists page](https://gist.github.com/mine), and open your supporters Gist.<br>
You'll notice the URL looks something like this: <br>
![https://gist.github.com/peri-perihelion/f90033d3cf0476ad59a8f467c84a6d13](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/vrchat/gist-url.png)

Append `raw` to the end of it, and visit that link. <br>
![https://gist.github.com/peri-perihelion/f90033d3cf0476ad59a8f467c84a6d13/raw](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/vrchat/gist-url-raw.png)

It should look like this, the actual raw text in your Gist file. <br>
![https://gist.githubusercontent.com/peri-perihelion/f90033d3cf0476ad59a8f467c84a6d13/raw](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/vrchat/gist-raw.png)

Notably, the link has changed from `gist.github.com` to `gist.githubusercontent.com`. This new link will allow us to fetch the latest contents of your Gist file, without needing to do any fancy text parsing, and without using redirects.

Copy the aforementioned URL, and place it into the GistURL field on the SupporterLoader. <br>
![A screenshot depicting the Unity Inspector Panel of the SupporterLoader](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/vrchat/supporter-loader-gisturl.png)

Hit play, and it should display the contents of your supporters from the Gist file. <br>
![A screenshot of the SupporterLoader working properly in Unity](https://github.com/peri-perihelion/VRC-SupporterBot/blob/master/images/wiki/vrchat/supporter-loader-working.png)
<br>Congrats! The tool is fully set up, and should be ready for you to use in your world.
