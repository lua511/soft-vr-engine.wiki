#3D Find Difference Full VR Demo compatile with baofeng mojing SDK

#VERSION

v1.0

Initial release.

#STEP BY STEP GUIDE FOR PLAYING

**DO READ THE UPPER CASE PART if you donot want to read all of them.**

the upper case part is always like this(yeah,with two lines):

* **LIKE THIS WHICH IS IMPORTANT.**
* **like this which is important.** 

##ONE WORD HINT

cursor operation:

* **ALT KEY FOR MOVE**
* **alt key for move**


* **CTRL KEY FOR ROTATION**
* **ctrl key for rotation**

##1. open the [JfEntryMenu] scene

* go to [Scenes] (Assets/Jifeng/Scenes) folder,there are three scenes [JfEntryMenu] [JfDecryptionDemo] [JfAgileDemo]

* double click the [JfEntryMenu] scene file that will open the scene.

##2.play the [JfEntryMenu] scene

* click [play] button in the toolbar of unity editor.

* the unity editor should enter play mode.

##3.move cursor

* **MOVE MOUSE WITH ALT KEY HOLDING TO MOVE FOCUS POINT.**
* **move mouse with alt key holding to move focus point.**

* HOLD ALT key ( the alt key is on the keyboard,usually near CTRL or SPACE key ) 
* move mouse in the game area.
* you should see the cursor flag(the flag is a cross represented by a horizontal red line and a vertical blue line) is moving.

##4.click button

* **TO FIRE BUTTON,YOU NEED MAKE A SLIDE GESTURE.**
* **to fire button,you need make a slide gesture.**

* the buttons on this scene is all left-to-right slide buttons.
* move cursor to [Find the Single] wall session.there is only one button on the wall.
* move the cursor to the left of the button.
* move cursor form left to right smoothly that will fire the button's on click event.


##5.enter [JfDecryptionDemo] scene

* after the button on [Find the Single] wall fired,the [JfDecryptionDemo] scene will be loaded.
* move cursor is just the same like in the last scene,move mouse with ALT key holding.

##6.play [JfDecryptionDemo] scene

* **GAME TARGET IS FIND THE SINGLE DICE**
* **game target is find the single dice**

* the [JfDecryptionDemo] is just like a box.you are in the center.
* you can look around by ALT-Mouse move action.
* the are many dices on top/bottom/left/right/front/back wall.
* most of the dices have the other same one which may have some rotation/position offset.
* only one is single.
* the target is find the single one.

##7.how to select an target in [JfDecryptionDemo] scene.

* **KEEP CURSOR ON A TARGET FOR A WHILE WILL SELECT THE TARGET.**
* **keep cursor on a target for a while will select the target.**

* in this scene the target is the dices.
* while focusing on the dice,the dice will change color for hinting the selecting.
* the color will change from black to yellow then light blue then red,after a while in red color,the select event will be fired.
* if you have selected the right dice,you win the level.or else,you can try again.

* **SELECT EVENT WILL BE FIRED AFTER SOME WHILE FROM CURSOR STOPED ON A TARGET**
* **select event will be fired after some while from cursor stoped on a target** 

##8.leave the scene

* [back to main menu] ui will be shown after the level was completed(win or lose).
* same,slide the [OK] button for firing on click event.

##9.enter [JfAgileDemo]

* move cursor on the wall [Light the Fire]
* slide the button on the wall will enter the [JfAgileDemo] scene.

##10.play [JfAgileDemo]
* there are many balls in the scene.
* the normal ball is under blue background with green marks.(just looks like the earth)
* the ball with other color is the target which you should select it as soon as possible.
* at the first,the target ball is white,then dark yellow,then red.final lost if you donot  make the selection.

* **THE LEVEL TARGET IS TO LIGHT ALL BALLS AS SOON.LIGHTING IS JUST HOLDING CURSOR ON TARGET FOR A WHILE**
* **the level target is to light all balls as soon.lighting is just holding cursor on target for a while**

* about how to select a ball.
* move cursor on a ball,the ball will be colored with a white belt.
* keep focusing on the ball,the color of belt will change from white to yellow.then select event will be fired.


##11.leave the scene

* [back to main menu] ui will be shown after all balls are lighted or you fail to light the target ball.
* slide the [OK] button for firing on click event,that will leave the scene,back to the main menu scene.

##12.select level

* in the [JfEntryMenu] scene
* between the [Find the Single] and [Light the Fire] wall is the level select session.
* there are two slide buttons on the level select session.
* between the two slide buttons is current level number.

* **MOVE THE CURSOR ON A BUTTON FROM LEFT TO RIGHT WAS CALLED A SLIDE OPERATION.**
* **move the cursor on a button from left to right was called a slide operation.**

* slide the button named with [-] will decrease the current level number.
* slide the button named with [+] will increase the current level number.


#STEP BY STEP GUIDE FOR EDITING LEVEL DATA

the level data is sotred by unity prefabs.when loading level data,we parse/pick data from the special prefab.

so,the fact of making level profile data is to create a prefab.

sure,game object which is used for storing level profile data must follow special hierachy.THERE ARE two menu items under **Window/SoftVrEngine** menu.THAT'S THE START POINT FOR CREATING LEVEL DATA.

it's very good for creating new level or editing old data by creating a new empty scene.this can avoid mischanges of old/using scene.

* **THE MENU ITEMS ARE UNDER Windows/SoftVrEngine**
* **the menu items are under Windows/SoftVrEngine**

## JfDecryptionDemo

1. create a new scene
2. create a data object by menu **Window/SoftVrEngine/New FindLevel**
3. so here are six children of the root object.*the find level is like a box which has six walls.*
4. on inspector,click grid in the editor area which will add/remove a point.
5. only rotation will take effect on the point object
6. rename the root object as you wish
7. save it as prefab
8. register it on the game scene,by dragging prefab to GameEnv.
9. discard the scene,we do not need it.

##JfAgileDemo

1. create a new scene
2. create an data object by menu **Window/SoftVrEngine/New SpaceLevel**
3. create point which is stand for selectable object in game by NewPoint button
4. refer lines is usefull sometimes,enable it by the checkbox.
5. for a special point,move it as you like
6. there are some buttons for helping movement.like AlignGrid,ShiftUp,ShiftLeft,ShiftDown,ShiftRight.
7. rename the root object as you wish
8. save it as prefab
9. register it on the game scene,by dragging prefab to GameEnv.
10. discard the scene,we do not need it.

#CREATE NEW SCENE STEP BY STEP 

1. drag SVECamera ([Assets/Jifeng/Prefabs/SVECamera]) into scene
	1. reset the position and rotation.
2. drag Overlay ([Assets/Jifeng/Prefabs/Overlay]) into scene
	1. reset the position and rotation.
	2. change colora and colorb as you like
	3. change thickness
	4. change radius
3. drag JfUtils ([Assets/Jifeng/Prefabs/JfUtils]) into scene
	1. reset the position and rotation
4. drag CustomCanvas ([Assets/Jifeng/Prefabs/CustomCanvas]) into scene
	1. reset the position and rotation
	2. set ui elements
5. drag CustomEventSystem ([Assets/Jifeng/Prefabs/CustomEventSystem]) into scene
	1. reset the position and rotation
6. create a new gameobject on root.
	1. reset the position and potition
	2. change the name to gameutil
	3. GameEnv script should exists in the scene.you can satisfied this guideline by other ways you like.  
7. create a new gameobject as root of game elements
	1. reset the position and rotation is advised.
	2. named the object with gameable is what I used to do.
	3. you can imitate the exists scenes.
	4. hint,you need your own create script for creating the game world elements.

#WHAT IS THIS

Many VR games need a joystic or some other input devices that are just like common games.

Many players do not have any input device.VR is so hot recently,many players want to try what VR is but they may not have expensive devices.there are may cheep VR glasses like cardboard,which is simple made of glasses and a special box.sure,many simple glasses like cardboard do not have any input device.

This demo is a full game what does not need any input device.the glasses itself is enough.

**ACTUALLY,IT RUNS ON MOBILE PHONE,THE HEAD MOTION IS ONLY INPUT.IF YOU CANN'T UNDERSTAND THIS,SIMPLE CHECK HOW GOOGLE CARDBOARD WORKS.**

**actually,it runs on mobile phone,the head motion is only input.if you cann't understand this,simple check how google cardboard works.** 

#WHAT IS IN

A sample/simple VR SDK engine.

A full demo with two kind of game.

compatible with baofeng mojing SDK.A editor script for changing SDK between the sample SDK and baofeng mojing SDK.


#ABOUT SDK SWITCHER

* **IMPORTANT IF YOU WANT TO USE BAOFENG MOJING SDK.**
* **important if you want to use baofeng mojing sdk.**

It's full compatible with baofeng mojing SDK.more,there is a ready for using SDK switcher script.IT'S <code>JfSoftVrEngineWindow.cs.txt</code>.

* **THE SCRIPT IS JfSoftVrEngineWindow.cs.txt,YOU NEED CHANGE THE FILE NAME BY YOURSELF**
* **the script is JfSoftVrEngineWindow.cs.txt,you need change the file name by yourself**


the default <code>JfSoftVrEngineWindow.cs</code> script is just a place holder.

NOTE,the baofeng mojing SDK may change,for better compatible with it,I have created an open source project for updating.

here it is :https://github.com/lua511/soft-vr-engine

to use the switcher, you need first install the baofeng mojing SDK.please make sure the SDK can work without error.

#BACKGROUND

* **SKIP THIS BACKGROUND SESSION PLEASE UNLESS YOU WANT TO KNOW SOME OF THE BACKGROUND.IT'S JUST USELESS STORY.**
* **skip this background session please unless you want to know some of the background.it's just useless story.**

I have many friends who are very familiar with unity game developing. more and more friends are talk about VR games recently.so I realized VR is becoming hot and hot.

Many guys think VR is more based special VR hardware,although they have been familiar with unity game developing,they never consider to do some VR developing tries before bought some very expensive devices.

so I decided to make a realy/full VR game demo.mean while,the demo should be very easy to understand.I also have an extra design guideline which is the demo should be a good mini core for developing lare & full games.

at the first,I decided to make a game demo for showing how VR is simple.the demo should use pure unity technique only.the first thing to do is how to show.I make the **SoftVrEngine** for showing.

then,for the purpose of reuse,I made the **Utils** that can be used in other projects by design.

finally,I made the **DemoSoftVr** which is the target demo.

while I was coding the demo,I found baofeng mojing glasses in local store at very low price,then I bought one.the glasses is like google cardboard very much. 
 
then I think some people who purched this demo may also had the same glasses in hand.why not making the demo ready to use for baofeng mojing SDK.so I make some change for better compatile with baofeng mojing SDK.because the change,it's very very easy for using baofeng mojing SDK.I even provided a switch SDK script in the package.with the menu provided by the edit script,you can change SDK by simple clicking. 

NOTE,I am not an artist,most of the textures & sprites are very simple.but all shiped with psd files,sure,I drew them by myself.feel free to change or replace them.

#SCRIPTS

for programmers, I put a ScriptSummary.md.txt file under Assets/Jifeng/Scripts folder.the file containts sumary comments for all the scripts.

I also put a PrefabsSummary.md.txt under Assets/Jifeng/Prefabs folder.the file contains summary comments for all the prefabs.

for a better looks,I put the document on github:

https://github.com/lua511/soft-vr-engine/wiki/Readme.md.txt

<strike>I promise,the content on github is as same as this document.</strike>**now the document which is on github is an extension of the document which is shipped by the unity package.**
