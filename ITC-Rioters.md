# Introduction
ITC rioters adds a module that turns all those who are synced to it into rioters, AI that will throw random objects at the assigned side. This is largely to add a nuisance element to missions, distracting players from their objectives by having random object be thrown at them (including some larger objects). With creative scripting, it also allows enemies to be concealed within a rioting crowd.

# For Mission Makers
To create a riot in one of your missions, first start by placing the rioters (it doesn't matter what group they are in or what side they are on, as the module will adjust these automatically):
![](https://i.imgur.com/3b56av9.jpg)

Then place the 'ITC Experimental Rioters' module under 'ITC Experimental', and select a side from the drop down. This will set the side of the rioters, so if you wish them to attack blufor units, set them as opfor, or if you want them to attack opfor units, set them as blufor. Setting them as independent can allow your rioters to throw objects at both blufor and opfor, depending on your independent allegiance settings:
![](https://i.imgur.com/o7QrEgV.jpg)

Select all of your rioters, right click on them, go to Connect>Sync To, then select the riot module:
![](https://i.imgur.com/3gMlnTg.jpg)

![](https://i.imgur.com/EvF0S23.jpg)

Now your rioters will throw objects at BluFor! However, they will also move around quite a bit, as they try to find the 'best' position, in the AI's mind at least, from which to throw bottles/cans/chairs at you. To stop them from doing this, you can put the following in their init field:
`this disableai "path"; this setUnitPos "up"`

And your guys will begin to riot!

[![IMAGE ALT TEXT](http://img.youtube.com/vi/mFCQq92vde8/0.jpg)](http://www.youtube.com/watch?v=mFCQq92vde8 "Video Title")


# For Scripters
The module function simply creates a group of the assigned side, set's its combat mode to "RED", and then calls the function itc_exp_fnc_rioter on each synced object (so long as the object is a person).

itc_exp_fnc_rioter has the params _unit and _group - the unit being effected and group it will join, for example:
`[this,group1] call itc_exp_fnc_rioter;`

itc_exp_fnc_rioter  takes away all weapons and magazines and adds a riot object, adding a new one if it is thrown, checking every 5 seconds.