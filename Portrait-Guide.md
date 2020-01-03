I'm going to try to explain `position.txt` and `light.txt` located in `Warcraft-Guardians-of-Azeroth\.artist_resources\portraits\<portrait name>`. These files contain model coordoinates and angles for use in the WoW Model Viewer. We have these files so we can place models in the same position many times. _**ALWAYS CREATE SUCH FILES WHEN YOU ADD PORTRAITS FOR A NEW RACE!**_

First thing, _**NEVER ROTATE THE CAMERA!**_ This will make the coordoinates and angles useless. If you did it accidentally, just reload the model by switching to another model and back.

# position.txt
The first three numbers from `position.txt` are model coordinates that can be used in `View` > `Show model control` > `Position`, X, Y, Z respectively. The last three numbers are rotation angles, they can be used in the same place, they're rX, rY, rZ respectively.

# light.txt
The first three numbers from `light.txt` are light sourse coordoinates that can be used in `View` > `Show light control` > `Position XYZ`, X, Y, Z respectively. _**DON'T FORGET TO CHECK OFF**_ `Relative`_**!**_ Otherwise, the light sourse won't work. The last number from `light.txt` is a brightness of `Ambience` color. `Ambience` _**COLOR MUST BE COLORLESS!**_ To set the brightness, click on the color and select the right brightness.

Ok, now the model is in the same position and the light settings are the same. Take a screenshot and cut a portrait out.