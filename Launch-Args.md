# Launch Options

This page is a Work in Progress.

### Other source games
#### CS Source uses: 

`-dxlevel 80 +mat_dxlevel 80 +r_worldlights 16 +r_novis 1 +r_frustumcullworld 0 +c_frustumcull 0 +r_occlusion 0 +r_shadows 0 +mat_queue_mode 0 +r_unloadlightmaps 1 +mat_drawwater 0 -novid` so I am investigating how each one of these helps us get the most out of the source engine for RTX Remix to work optimally.

##### How do these affect VTMB?
For `-dxlevel 80` and `+mat_dxlevel 80` we know we can safely get down to 70 as that was previously done.

`+r_frustumcullworld 0` and `+c_frustumcull 0` helps with some culling (but some culling issues still occur such as the car park in Santa Monica).
Seems to be better with than without.

`+r_occlusion 0` and `+r_shadows 0` seem to not have a big effect, disabling shadows helps us so we want that too.


### Known fixes:
#### Culling issues

Adding `+r_frustumcullworld 0 +c_frustumcull 0` fixes some of the invisible floors as well as some walls.

Such as the floors on the blood bank (back entrance of the medical clinic in Santa Monica) and the tunnel that leads to the Pier.

<img src="https://github.com/CattoSalad/VTMB-RTX-Remix/assets/71943884/a702abee-9068-4013-9c61-83e6b3b95276" width="450" height="330">

Some walls for the car park in Santa Monica aren't affected by this change:
<img src="https://github.com/CattoSalad/VTMB-RTX-Remix/assets/71943884/5733b191-fccb-46d4-88ca-83d2c0ec0ead" width="1707" height="720">
