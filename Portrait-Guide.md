In this guide, I'll describe how we add portraits. Before you start, to learn basic things, read [the Portrait Modding Article](https://ck2.paradoxwikis.com/Portrait_modding). I recommend you to read only the **_Custom ethnicities_** paragraph, but you can read more if you want.

Also, it will be nice to install the [Portrait Builder](https://ck2.paradoxwikis.com/Portrait_Builder) to see your WIP portraits in real-time.

# Documentation
Before claiming a portrait, please check the following document if it's not already done or work in progress [here](https://docs.google.com/spreadsheets/d/1DHJKpOixvPAOrPX_KMjIpXkwCLY5DryjM2ToYDReXMk/edit?usp=sharing).
- _**Yes**_ means that the particular type of portrait or gear is done.
- _**No**_ means that the particular type of portrait or gear is available for claiming.
- _**Eyecolor**_ means that a particular variation uses a regular portrait with a special eyecolor. Whether a special skin is required is up to discussion.
- _**Static PH**_ means that there's a placeholder version of a portrait implemented, but lacks additional features like hair/facial hair/armor. **These should be generally prioritized for rework**.
- _**Static only**_ means that there's a limited or no possibility for implementing any further customization of a particular portrait (generally for races that are mere NPC/mob races in World of Warcraft).
- _**Regular**_ means that a certain subtype of a portrait/gear is _also_ a regular one, this designation is limited to races that always spawn with a specific being trait.
- _**Uses X**_ means that the portrait currently shares the same portrait/clothing set as another subrace in the same racial group. It might require slight rework to make them distinct from another subrace.
- _**WIP**_ means that there's a person already working on a rework of a portrait.
- _**NYI**_ means that there's might be a need for a particular type of portrait to be implemented in the future, but it requires prior work code-wise as well.
- _**High Priority**_ means that there's an immediate need for any type of portrait for a certain race, meaning that a _Static PH_ type of portrait can be made to fill the gap until the time a fully functional portrait (_if_ it is possible) is made.

# Preparations
First, let's install [the Model Viewer](https://wowmodelviewer.net/new/download/), a program that allows exporting WoW models. Open `Warcraft-Guardians-of-Azeroth\.artist_resources\portraits`, create two folders: `<race name>_male` and `<race name>_female`. If your race has only one gender or both look the same create only one folder: `<race name>`. In these folders, you're going to store your "assets" and information about your race.

We **RECOMMEND** use _**800 x 600**_ canvas size. It's can be set in _**View**_ > _**Set Canvas Size**_.

# Setting and saving positions in Model Viewer
Now let's open the Model Viewer and find the model we want. Before you start cutting images, I'll try to explain why we need `position.txt` and `light.txt` located in every folder of `Warcraft-Guardians-of-Azeroth\.artist_resources\portraits`. These files contain model coordinates and angles for use in the WoW Model Viewer. We have these files so we can place models in the same position many times. **ALWAYS CREATE THESE FILES WHEN YOU ADD PORTRAITS FOR A NEW RACE!** And store these files in the folders you recently created.

First thing, **NEVER ROTATE THE CAMERA!** This will make the coordinates and angles useless. If you did it accidentally, just reload the model by switching to another model and back.

## position.txt
The first three numbers from `position.txt` are model coordinates that can be used in _**View**_ > _**Show model control**_ > _**Position**_, X, Y, Z respectively. The last three numbers are rotation angles, they can be used in the same place, they're rX, rY, rZ respectively.
We recommend turning your portrait model _**-65 degrees**_ (I mean left-right, ignore up-down direction). This is the most common rotation angle we use.
Your camera should be at the eye level of the model.

<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/B6zSpwb/image.png)

</details>

## light.txt
The first three numbers from `light.txt` are light source coordinates that can be used in _**View**_ > _**Show light control**_ > _**Position XYZ**_, X, Y, Z respectively.
**DON'T FORGET TO CHECK OFF _Relative_!** Otherwise, the light source won't work.
The last number from `light.txt` is a brightness of _**Ambience**_ color. **_Ambience_ COLOR MUST BE COLORLESS!** To set the brightness, click on the color and select the right brightness. We recommend using gray Ambience with brightness set to _**70**_.
The light source should be on your right approximately at the level of the model’s head or higher.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/CPQ8b6V/image.png)

</details>

# Saving screenshots
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/4P9ChNJ/image.png)

</details>

After you get the right angle and lighting, let's get rid of hairs and clothes. Open _**View**_ > _**Show model control**_ and take a look at _**Geosets**_. Find here everything you don't want to see on a clear model: usually, it's hairs, clothes, etc. because they go to another layer.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/rbBKdpF/image.png)

</details>

Now, the model is ready for screenshots. Click **_File_** > _**Save Screenshot**_. If you want to cut features, be ready to make a few screenshots. Let's save these screenshots in the folders we created in `Warcraft-Guardians-of-Azeroth\.artist_resources\portraits`.

# Cutting screenshots
Open in our image editor. I prefer to use [GIMP](https://www.gimp.org/) and recommend you to do the same. Open the first screenshot and drag-and-drop others (if you have any) thus creating new layers.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/RSWVTr9/image.png)

</details>

It's time to cut, but before doing it, let's mark the are we're cutting. Compare the distance between the eyes and their position of your portrait to the vanilla portrait. One vanilla exemplar is located in `Warcraft-Guardians-of-Azeroth\.artist_resources\portraits`, the file is `western_male_base_1.tga`. It's done to make sure your portrait isn't too close/far and positioned right. Drag and drop the exemplar, change opacity, and resize it a bit to compare to your portraits.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/qCQ76fK/image.png)

</details>

The size of the exemplar is the area we're going to cut in all your screenshots (no matter what: hairs, faces, clothes). Let's mark it somehow by creating a giant black square on a new layer we will call `borders`. Now you can save this file in the folders we created in `Warcraft-Guardians-of-Azeroth\.artist_resources\portraits` and delete screenshots from WoW Model Viewer since we have them all in the file.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/GTZ38nx/image.png)

</details>

Select an area by clicking the `borders` layer, _**Alpha to Selection**_. At the top panel, click _**Image**_ > _**Fit Canvas to Selection**_. Click on all the layers and press _**Layer to Image Size**_. Finally, let's resize it to the right portrait size, _**152x152**_ in _**Image**_ > _**Scale Image**_.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/F79wfzz/image.png)

</details>

Check _**Snap to Canvas Edges**_ in _**View**_ at the top panel. Pick _**Ellipse Select**_ (hotkey is _**E**_) and select the entire canvas, right-click on the canvas, **Select** > _**Invert**_. Press the key _**Delete**_ to delete everything outside the circle.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/wQ6bH19/image.png)

</details>

These images are finished, so you can save them right in the mod files: `Warcraft-Guardians-of-Azeroth\gfx\characters\<your race>_female/male` for the future use in sprites.

# Cutting  hairs and clothes
The first thing I want to say: **YOU DON'T NEED TO CUT HAIRS OF DIFFERENT COLORS**. We will make them black and white at the end because CK2 allows to paint them any color you want.

When we know how to get basic images, let's do something more impressive. If your race has hairs or you want to put clothes on it, there's an interesting way how to cut them. So, we have our clean model (no hairs, no clothes), now, let's save another screenshot with added hairs and drag-and-drop it.
<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/RY8STCR/image.png)

</details>

The only difference between these screenshots is the hair, so we can easily cut it. Move the no-hair layer at the top and select _**Mode Grain extract**_.

<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/N7HR7ks/image.png)

</details>

The gray area is what we need to remove to get hairs only. Pick _**Select by Colour Tool**_, check _**Sample merged**_, set _**Threshold**_ to _**0**_. Make sure you selected the yes-hair layer and press _**Delete**_.

<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/gFkWR3K/image.png)
![](https://i.ibb.co/mHD872J/image.png)

</details>

Make your hairs black-and-white by clicking _**Colours**_ at the top panel, _**Colourise**_, setting _**Saturation**_ to _**0**_.

<details>
<summary>Click to expand</summary>

![](https://i.ibb.co/xmf7YCR/image.png)

</details>

Repeat the steps we used to save basic images: select the right area, resize it, and place it in the mod files. If you have a few hairs (clothes), place them in the same file one after another.

The written above (except making black-and-white) works fine with the clothes and headgears. Just a few tips:
- Unlike the hairs, the clothes and headgears are limited to 12 frames in the file in this order: 
  - Royal clothes 1 (for emperors)
  - Royal clothes 2 (for kings)
  - Royal clothes 3 (for kings)
  - Noble clothes 1 (for kings)
  - Noble clothes 2 (for dukes, counts)
  - Noble clothes 3 (for dukes, counts)
  - Modest clothes 1 (for courtiers)
  - Modest clothes 2 (for courtiers)
  - Modest clothes 3 (for courtiers)
  - Shady clothes (for spymasters and mages)
  - Martial clothes (for marshalls, commanders)
  - Prison clothes (for prisoners, usually we just keep them naked :3)

# Final words

Now we have fine-looking sprites, how to use them explained in [the Portrait Modding Article](https://ck2.paradoxwikis.com/Portrait_modding#Custom_ethnicities) I mentioned above.