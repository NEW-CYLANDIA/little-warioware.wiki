Hello! Thank you for choosing Little Warioware for all your microgame-creating needs. Whether you're a seasoned dev or a total newbie, I'm hoping that you'll find this guide equally welcoming and easy to follow. If not, let me know so I can fix it!

For the purposes of this guide, I'm going to assume you're somewhat familiar with Nintendo's WarioWare series and the basic concept of a microgame. If you're not, I recommend checking out some [longplay videos on YouTube](https://youtu.be/XLg1zLXTnL0?t=168) or [reading up on the finer details via MarioWiki](https://www.mariowiki.com/Microgame).

# Getting Started With Godot

Before we can do much of anything, we'll need to download Godot Engine. This project uses the LTS (Long-Term Service) version 3.5.2, which you can get here: https://godotengine.org/download/3.x/

# Getting Started With GitHub

All code for this project (including individual microgames and their related assets) is stored in a "repository" on GitHub. In order to make your own microgame, you'll want to "clone" this repository to your computer, creating a local copy for you to tinker with as much as you'd like.

I recommend [GitHub Desktop](https://desktop.github.com/) as an easy way of managing the project on your local computer. Once you've got it installed, you can simply [click here](x-github-client://openRepo/https://github.com/NEW-CYLANDIA/little-warioware) and GH Desktop will prompt you to start the cloning process.

![clone_project](https://github.com/NEW-CYLANDIA/little-warioware/assets/36773942/47d5b48d-27f1-4023-a6c0-6bfd2ae32ad8)

Once the clone is complete, it's time to open the project!

# Opening The Project

Once you have successfully installed Godot v3.5.2 and made a local copy of the GitHub repo, you're ready to start making a microgame!

Open Godot and you'll see the Project Manager window. Click the "Import" button and navigate to the `project.godot` file at the root of the repo folder you cloned in the last step. Hit "Open", then "Import & Edit", and you're in!

![import_project](https://github.com/NEW-CYLANDIA/little-warioware/assets/36773942/d8752d1e-cf35-4bf6-ae2d-49856f007171)

# The Example Microgame

The quickest way to get started from here is `Project > Tools > Create New Microgame`. This will copy the included example microgame folder into `res://microgames/my_cool_microgame/`, open `microgame.tscn` (which is the "scene" that will load when your microgame starts), and `metadata.tres` (which contains some important context about your microgame - make sure this is up-to-date before submitting!) in the Inspector panel.

<img width="577" alt="create_new_microgame" src="https://github.com/NEW-CYLANDIA/little-warioware/assets/36773942/1bea0341-332b-474a-b86c-4c48b9e10c32">

The example is a very simple microgame in which the player is asked to press the "action" button a number of times (which increases depending on difficulty level). All of the relevant logic is included in the `my_cool_microgame.gd` script, which has plenty of comments to provide additional context and tips.

Want to try out the microgame? Just click the "Play Scene" button in the top right corner of the editor and it'll loop for as long as you can survive!

![preview_microgame](https://github.com/NEW-CYLANDIA/little-warioware/assets/36773942/22ddacd5-e611-4a6c-a469-8d27cb86410b)