IGNORE ALL OF THIS RIGHT NOW

If you would like to add your own animals and growth data for your map, then you need to do the following

1. Copy animals.xml and growth.xml (both of these files can be found in the /data directory under the season mod into the root folder of your map) and then modify them.
1. Rename the files to seasons_animals.xml and seasons_growth.xml
1. Copy mapDir.lua from the /map directory under the season mod into the root folder of your map
1. Add the following into your map's modDesc.xml file

`<extraSourceFiles>
        <sourceFile filename="mapDir.lua" />
    </extraSourceFiles>`
