If you would like to add your own animals and growth data for your map, then you need to do the following

1. Create your own version of animals.xml and growth.xml (both of these files can be in the /data directory under the season mod
1. Place them in the root folder of your map and rename them to seasons_animals.xml and seasons_growth.xml and 
1. Copy mapDir.lua from /src directory under the season mod into the root folder of your map
1. Add the following into your map's modDesc.xml file

`<extraSourceFiles>
        <sourceFile filename="mapDir.lua" />
    </extraSourceFiles>`
