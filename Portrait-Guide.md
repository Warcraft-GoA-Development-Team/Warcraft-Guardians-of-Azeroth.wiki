In this guide, I'll describe how we add portraits. Before you start, to learn basic things, read [the Portrait Modding Article](https://ck2.paradoxwikis.com/Portrait_modding). I recommend you to read only the **_Custom ethnicities_** paragraph, but you can read more if you want.

# Preparations
First, let's install [the Model Viewer](https://wowmodelviewer.net/new/download/), a programm that allows to export WoW models.

# Saving positions in Model Viewer
Now let's open the Model Viewer and find the model we want.
I'm going to try to explain `position.txt` and `light.txt` located in `Warcraft-Guardians-of-Azeroth\.artist_resources\portraits\<portrait name>`. These files contain model coordoinates and angles for use in the WoW Model Viewer. We have these files so we can place models in the same position many times. **ALWAYS CREATE SUCH FILES WHEN YOU ADD PORTRAITS FOR A NEW RACE!**

First thing, **NEVER ROTATE THE CAMERA!** This will make the coordoinates and angles useless. If you did it accidentally, just reload the model by switching to another model and back.

## position.txt
The first three numbers from `position.txt` are model coordinates that can be used in _**View**_ > _**Show model control**_ > _**Position**_, X, Y, Z respectively. The last three numbers are rotation angles, they can be used in the same place, they're rX, rY, rZ respectively.

## light.txt
The first three numbers from `light.txt` are light sourse coordoinates that can be used in `View` > `Show light control` > `Position XYZ`, X, Y, Z respectively. **DON'T FORGET TO CHECK OFF _Relative_!** Otherwise, the light sourse won't work. The last number from `light.txt` is a brightness of _**Ambience**_ color. **_Ambience_ COLOR MUST BE COLORLESS!** To set the brightness, click on the color and select the right brightness.

Ok, now the model is in the same position and the light settings are the same. Take a screenshot and cut a portrait out.