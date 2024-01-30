# Launch Options

This page is a Work in Progress.

### Other source games
#### CS Source uses: 

`-dxlevel 80 +mat_dxlevel 80 +r_worldlights 16 +r_novis 1 +r_frustumcullworld 0 +c_frustumcull 0 +r_occlusion 0 +r_shadows 0 +mat_queue_mode 0 +r_unloadlightmaps 1 +mat_drawwater 0 -novid` so I am investigating how each one of these helps us get the most out of the source engine for RTX Remix to work optimally.

### Known fixes:
#### Culling issues

Adding `+r_frustumcullworld 0 +c_frustumcull 0` fixes some of the invisible floors as well as some walls.

Such as the floors on the blood bank (back entrance of the medical clinic in Santa Monica) and the tunnel that leads to the Pier.

<img src="https://github.com/CattoSalad/VTMB-RTX-Remix/assets/71943884/a702abee-9068-4013-9c61-83e6b3b95276" width="450" height="330">


