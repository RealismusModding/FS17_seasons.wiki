Please comment and add more features that we can discuss. This will be the initial brain storming page. Each of these features, or epics will be created as a project, or a milestone. We can think of a collection of "issues" to form part of a milestone, which forms a part of project. Check out projects for an example. Once we have some sort of a frame work and the basics defined, I can convert these into issues as todos and it's easier to discuss them using the comments feature. 

Thinking about this further, it will probably be easier to have these as the initial issues, because the comment feature gives far more readability

### Suggested Feature Priorities

Urgent, High, Medium, Low

The priorities below are suggested, nothing in stone. 

## Crop Cycles and Season Length (FP: Urgent)

**Akuenzi:** We're working on this crop growth thing at the moment.  Right now it sets the growth cycle ONCE for all crops.  Is there any reason we couldn't set this mod up to change the growth cycles during the game?  With a counter of some type thrown in there, it seems like a way could be found to get the grass to grow at the right times... or the growth times could even be elongated over the designated 'winter' time, and then be adjusted when spring hits.

Something should likely be built in to notify the player as to which season they are in at any given time.  I suppose it could even be linked up with a 'real' year if you wanted.  Maybe a 'day' in Farming Sim could be treated the same as 1 week in real life?  That'd be 52 days for a complete cycle.  The specific day could even be chosen at random within a particular week to make it look more 'normal.'  And the crops could be timed with it...

**Seb:** Need to decide the initial design of this as discussed. Two options that I see

1. Setting growth initially and let the growth dictate the cycle. For example, could set the season length based on a calculation using the growth cycle, or could check the growth every hour, or whatever, and decide to skip to the next season

1. Have a set period for a season (configurable). Based on an initial table of fruit seeding and growth times. Then force the growth to comply with the season and change it accordingly as the game clock progresses. This seems more technically challenging, but looks like a far more elegant solution.  In the update (or maybe updatetick?) we could have code which basically sleeps for 60 minutes, wakes up, checks growth and manipulates it as appropriate and then goes back to sleep. This option is more inline what your thoughts. 

## Implement straw swaths for soybean and canola (FP: High)

**Seb:** I’ve added a straw swath to canola and it’s dropping onto the ground from the harvester. I can pick it up. But the animation of it coming out of the harvester is missing. The swath just appears after the harvester, which looks quite disconcerting. Further investigation is required. 

## Modify straw swaths output for barley and wheat to match real life (FP: Medium)

**Seb:** Looks pretty easy to do, but need some real life info on this. 

## Prevent harvesters and seeders from working in the wrong season (FP: Medium)

**Seb:** When you try to harvest during rain, a message appears that you cannot do it. I see a simple implementation similar to that. Detect what the player is doing and then prevent the action. A more complicated solution: allow the player to do it, and make crops fail. This will be heavily dependent on how we implement the crop cycle / growth length, so should be parked for now. 

## Weather (FP: Low / Medium)

**Akuenzi:** Messing around with visual effects to show seasons - **Seb:** I see this as a low priority for now (FP: Low)

**Akuenzi:** Maybe it's impractical to have snow fall... but it might be possible to make things feel a bit more chilly by changing the background.  Maybe even the temperatures could be messed with to make them appear more accurate. Seb: Will need to dive into the game to see if we can manipulate the temperatures and rain probability. Higher priority than visual effects (FP: Medium)

## Other things

**Seb:**
* How do we not conflict with Soil Mod? No idea right now
* Need to consider the effect this will have on the game's economy. If a player cannot sow and harvest all in one day and with the addition of long crop growth cycles, this will make the game unplayable without cheating in my opinion. I have tried figuring out how to reduce the AI worker wages and I cannot do it. It's all in AIVehicle specialization. 

self.pricePerMS = Utils.getNoNil(getXMLFloat(self.xmlFile, "vehicle.ai.pricePerHour"), 2000)/60/60/1000;

https://gdn.giants-software.com/documentation_scripting.php?version=script&category=70&class=1546#load21532

Normally you would overwrite that, but I have no idea how to do this in Lua/FS and I am not sure if it's possible. It may not be, since there are no mods that do it. I have spent time trying to figure this out and I am none the wiser. 

* Same theme as above (economy), reduce vehicle daily maintenance costs. The repairVehicles mod is an excellent example of what can be done. Ideally, in my opinion, there should be no daily maintenance cost, only a service every x amount of hours. 






