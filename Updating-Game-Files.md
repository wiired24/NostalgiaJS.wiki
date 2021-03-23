Games in Nostalgia are stored in what's called JSON format. 
The files can be located in `NostalgiaJS/games/{name-of-game}/configs/data.json` <br>or in `NostalgiaJS/steam/games/{name-of-game}/configs/data.json`

These files typically look like this 
```json
{

"name":"Super Mario World (U) [!]",
  "rom":"/home/user/roms/snes/Super Mario World (U) [!].smc",
  "emulator":"/home/user/Desktop Development/Git/misc/NostalgiaJS/libretro/cores/snes9x_libretro.so",
  "image":"/home/user/roms/snes/media/screenshots/Super Mario World (U) [!].png",
  "video":"/home/user/roms/snes/media/videos/Super Mario World (U) [!].mp4"
}
```
If you want to modify the image that your game loads with it is as simple as changing the path in the image field. Maybe you wanna swap out the emulator for a different one instead? Cool, just modify the path to the emulator. Next time Nostalgia loads it will pull the most current information from your games data.JSON file. That's how you can update or edit your game data in NostalgiaJS. Everything is pretty much customizable with a little JSON.