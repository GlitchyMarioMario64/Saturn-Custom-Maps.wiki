# **_This is a work in progress_**

Hey! you wanna port custom maps into Saturn? Well, you're on the right page!

## _**NOTE: This guide assumes you have prior knowledge of Blender and Fast64 - if you're new to that sort of thing, I highly recommend [watching this YouTube playlist](https://youtube.com/playlist?list=PLQvIZAX4oV0nlvI9ht8BBzi2wHA-BdOjU) and familiarize yourself with the process. Also, Saturn wasn't made for Custom Maps so it might not work as well sometimes.**_

### Requirements

- [Blender](https://www.blender.org/) 2.82 or higher
- [Fast64](https://github.com/Fast-64/fast64) Blender Plugin
- [Visual Studio Code](https://code.visualstudio.com/)

### Basic Setup

The first thing you will want to do is download this [SM64 Decomp Level blend](https://cdn.discordapp.com/attachments/1116035582460702813/1116056332651475044/SM64_level_template_by_someone2639_V5.blend) which sets up everything for you.

Once you're in the blend, you can get rid of the cube and add your map to the blend. _Make sure the map isn't too high poly (like 40,000+ faces/Paper Mario: Origami King's Toad Town Map) or else Blender will freeze when you try to export_! Hold shift on your map and drag it to the **Area 1** Object. This will make it so your level is actually in Saturn.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/108259e8-35fe-41b8-9f6a-81304a29ed1f)


Now to export the map, navigate to **SM64** - **SM64 File Settings** and set up your **Decomp Folder** as your custom Saturn repository. Then lastly, set up the level you would like to overwrite and click **Export Level**. (**Don't overwrite Castle Grounds, Castle Inside, or Castle Courtyard! Saturn will crash!**)

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/4d3af489-74ba-4fe7-a7a9-3cfebde3414f)

Now all you gotta do is compile the custom repository and when you go to that level, your map should be there! (Make sure the custom build is closed whenever you need to compile)

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/700108c7-4bf3-4c1f-b4a1-90417083cb64)


### Objects

To add objects like Doors and Trees, we are gonna have to do some coding.

### Editing Level Names

You can edit the level names so you don't have to memorize which level overwrites what map. This will also require some coding!

### Porting Project64 Maps

Basically what you want to do is just rip the map with VRML. Although VRML rips them in a way that...make them work like _Glowshire_