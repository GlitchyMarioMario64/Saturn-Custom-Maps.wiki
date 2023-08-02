# **_This is a work in progress_**

Hey! you wanna port custom maps into Saturn? Well, you're on the right page!

# _**NOTE: This guide assumes you have prior knowledge of Blender and Fast64 - if you're new to that sort of thing, I highly recommend [watching this YouTube playlist](https://youtube.com/playlist?list=PLQvIZAX4oV0nlvI9ht8BBzi2wHA-BdOjU) and familiarize yourself with the process. Also, Saturn wasn't made for Custom Maps so it might not work as well sometimes.**_

### Requirements

- [Blender](https://www.blender.org/) 3.2+ for V5 or 2.93 for V4
- [Fast64](https://github.com/Fast-64/fast64) V5 or V4 (Blender Plugin)
- [Visual Studio Code](https://code.visualstudio.com/)

### Basic Setup

The first thing you will want to do is download this [Decomp Level blend for V5](https://cdn.discordapp.com/attachments/1116035582460702813/1116056332651475044/SM64_level_template_by_someone2639_V5.blend) or this [Decomp Level blend for V4](https://cdn.discordapp.com/attachments/707669947907833926/1127275448116723773/Fast64_Template_2.9_by_someone2639_1.blend) which sets up everything for you.

Once you're in the blend, you can get rid of the cube and add your map to the blend. _Make sure the map isn't too high poly (like 40,000+ faces/Paper Mario: Origami King's Toad Town Map) or else Blender will freeze when you try to export_! Hold shift on your map and drag it to the **Area 1** Object. This will make it so your level is actually in Saturn.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/108259e8-35fe-41b8-9f6a-81304a29ed1f)


Now to export the map, navigate to **SM64** - **SM64 File Settings** and set up your **Decomp Folder** as your custom Saturn repository. Then lastly, set up the level you would like to overwrite and click **Export Level** and click **Export Collision**. (**Don't overwrite Castle Grounds, Castle Inside, Castle Courtyard, or any Bowser Fight Levels! Saturn will crash!**)

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/18564794-0452-438f-b16f-e108c1b0e629)

Now all you gotta do is compile the custom repository and when you go to that level, your map should be there! (Make sure the custom build is closed whenever you need to compile)

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/700108c7-4bf3-4c1f-b4a1-90417083cb64)


### Objects

To make your custom map not just a model, you can add objects like Goombas and Doors to make your custom map feel like a level!

Navigate to **Add** - **Empty** - and usually I choose the **Plain Axes**, but you could also use the **Cone** too.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/81c4485e-f2e5-4790-9868-c13d58ebf23d)

Now go to the **Object Properties** Tab and change the **Object Type** to **Object**.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/be27fe7c-8d92-486a-acf8-fc215a5d8ce6)

In Visual Studio Code, navigate to **include/model_ids.h** and open it. This is where all the Objects in SM64 will be. _(don't worry there's a bunch more than what the screenshot shows)_

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/c051a0e5-6790-4e03-b007-26615f92d75c)

Copy the **MODEL_**"**OBJECT**" of whatever object you want to use.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/a4d9ed38-40ef-4133-bf3d-8fe2a3da0d6c)

and paste it into the Model ID

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/0887dd67-55d9-4de7-a7b1-86cb4d74cfeb)

Now we need to add the Behaviour of the Object. You can just click on **Search Behaviours** and search what you want your object to behave like.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/4a878e86-4d72-4af4-9b28-96c6483d639c)

After you've done this, you can now export the level. **But don't compile yet!**

Some levels, like Lethal Lava Land, don't have all of the objects we want, like Trees. So we have to add it ourselves.
In Visual Studio Code, navigate to **levels/(level you are overwriting)/script.c** and open it.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/9dd958a6-8055-4e76-a864-71431cae0d72)

Those **LOAD_MODEL_FROM_GEO(MODEL_**"**OBJECT**"**, **"**object**"**_geo)** stuff are all the objects that are in the level. Copy and paste one of them to a new line below the last one. Now go back to the model_ids.h file and copy and paste the **MODEL_**"**OBJECT**" and "**object**"**_geo** to where they should be and save the file.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/bf0e6cec-36d0-498b-a299-eb468450477f)

Now you can compile it and have an object in your custom map!

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/8e7bf323-0bed-4708-b277-14162988aa37)

Sometimes, you may end up with an error like this.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/8b23bdc5-2e30-43e1-8108-712bd35225cc)

We can fix this by going to **levels/(level you are overwriting)/header.h**. Copy and paste one of the geo lines and replace the original geo name with the object's geo name and save the file.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/a3f4e9d5-9ab8-4eb5-8c72-2b500788e7bc)

Now you shouldn't get the error anymore and your object should be there.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/49df2bb2-e45e-477a-b545-36ccd65f278d)

### Warps

This [video](https://youtu.be/BuCpjradzgc) explains warps very well. If you understood the video and are interested in fading, door, and instant warps, this other [video](https://youtu.be/10i_iZt_PuY) should help.

### Collision

For reasons I don't exactly know, there is a 90% chance that the collision in your maps will be bad. But thanks to sm64rise, I learned that you can _remake_ the collision so it's not as bad.

To make this fast and easy, there should be 2 meshes _(if you have waterboxes you can keep them by themselves)_ that you export. The **Visual Mesh**, which is your map, and the **Collision Mesh**, which is your collision.

If your visual mesh is complete, click on the mesh, navigate to **Object Properties**, and check **Ignore Collision**.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/2ab9bc8b-8d78-481e-bae6-5f243e16a4ce)

Now all you have to do is create your collision mesh. I would prefer just using simple meshes and try to place/modify them exactly where and how the mesh is. (_make sure you create a material for it_)

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/c526b4c3-8276-4a74-9395-e520dc25659c)
![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/e1d7ec98-8c99-424a-8c4e-d781035650a6)

If your collision mesh is complete, click on the mesh, navigate to **Object Properties**, and check **Ignore Render**.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/b423dc1a-42d7-42e5-82f4-bbf88dea8040)

Now after exporting and compiling (which doesn't actually take as long this time), you should have not 100% accurate collision, but good collision that you can hopefully work with.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/effad91f-087f-4727-aca6-cfe448e67312)

(it's been a while since he actually laid on something.)

### Editing Level Names

You can edit the level names so you don't have to memorize which level overwrites what map. This will also require some coding!

In Visual Studio Code, navigate to **src/saturn/saturn.cpp** and open it. At the end of the file, there will be level names that we can edit! Change the "Level" name to whatever you want to call it and save the file.

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/a246b49c-372d-4ce0-9fb4-9d8f6b6bf95a)

Afterwards, you just need to compile it and the names should be changed!

![image](https://github.com/GlitchyMarioMario64/Saturn-Custom-Maps/assets/107904394/3f803ddd-b186-40df-aabe-ebbc70633309)

### Porting Project64 Maps

I have discovered a new way to rip maps! It is [Quad64](https://drive.google.com/file/d/15dPBdiwoHaXvpPz9A-fkmvpPHdMnih5h/view) but when you select a level, it creates dump folders and in the **Dump_AreaModel** Folder there will be a .dae file which is the model of the level. _(Note that when you put the model on Blender it will not have the textures ready for you, so you will have to put them in yourself. There is thankfully a folder inside the **Dump_AreaModel** Folder that will have the textures from the level.)_

Unfortunately, A lot of custom maps are usually in savestates, which means you would have no choice but to use [VRML](https://www.itsmods.com/forum/attachment.php?aid=1125) and [N64MappingTool](https://github.com/Moltard/N64MappingTool/releases/download/v2.0/N64MappingTool_v2_0.zip) as I did for all the maps. The thing with VRML is that it creates multiple of the same materials and transparent textures won't be ripped correctly so you have to make them transparent yourself. This [video](https://www.youtube.com/watch?v=vz9dDyTTAGc) can guide you to ripping with VRML.