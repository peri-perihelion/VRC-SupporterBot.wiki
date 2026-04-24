## First Run
Download the build for your respective platform from [releases](https://github.com/peri-perihelion/VRC-SupporterBot/releases/latest), and unzip the file. For now, we'll ignore the unitypackage, as its covered later in the tutorial.

**As of April 24th, 2026, this Github repository is the only official download source.**

Inside is a single executable file. **Please keep in mind, this program has no user interface.**
- On Windows, this means that the program will always open a new command prompt window. 
  - As a reminder, if you don't trust a program, don't open it. 
  - I've made this program open source specifically so that you can look at the code for yourself, but its ultimately your machine, and your judgement call.
- On Linux, this means that opening the program will not open a new terminal window.
  - If you want to see the programs output, you'll need to explicitly open it through the terminal, like so: <br>
`[moth@nixos:/mnt/hdd1/Downloads/SupporterBot-Linux-2.1.0]$ ./supporter_bot`
  - The program will still properly run outside of a terminal, and close itself after the countdown, but you won't see its output.
  - Please don't open the program with sudo, it doesn't require sudo.

**With that being said;**
- When you open the program for the first time, it'll create a file named `settings.toml`. This is how you'll configure the program, and the file will have example values for each variable. 
- Some variables are optional, but will cause an error if they're removed. Instead, if you aren't using them, you should set them to a pair of empty quotes: <br> 
`preface = ""`
- If at any point you want to start over with your settings file, then you can just delete it. The program will create a new one next time you open it.

This setup guide should be followed in the order that it appears on the sidebar. Feel free to continue to the next step once you've created the `settings.toml` file.