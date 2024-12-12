# Textures
Coming from my previous _Quake_ level design project, [dmPrisonBreak](https://github.com/ThomasTheWest/quake-dmPrisonBreak/wiki/Texturing), I wanted to create more textures to better communicate the sort of atmosphere I wanted.

Having reused the metal bar texture for railings and prison bars from the dmPrisonBreak, there were two main things I needed for spAtlasPrison: pebbledash walls and metal catwalks.  
From scratch, I made some workable textures in Wally. My main intention with the pebbledash textures were to have colour-coded stripes to give a location some context. Orange stripes denoted prisoner areas, which would of course be swarming with infected inmates (ie. Zombies), while blue stripes denoted security areas, which were more secure and probably more likely to have loot in them, with the caveat that they may also have armed guards lurking inside.   I felt this provided a useful way for players to orient themselves and get a feel for what might be in store when they enter a room.

![stipes](https://github.com/user-attachments/assets/7074e1de-d8c5-477e-893b-42e4b3e7aa4e)  
Above: Orange rooms tend to be more chaotic, with scattered debris and obvious signs of rioting. Below: Blue rooms are more secure, with equipment stored and less apparent danger.

I made prolific use of _Quake_'s `func_detail_illusionary`to allow the transparent textures to render, as well as clip textures to act as colliders. This also allowed for characters to shoot through the catwalks and bars, creating more interesting combat encounters on the multi-level prison block.

The catwalk textures turned out to be quite versatile, and I was able to reusue them when making stairs and the security elevator.

![l1_atlas_2024-12-07_17-29-53](https://github.com/user-attachments/assets/489af953-0b14-435e-8949-662ca187b847)
![l1_atlas_2024-12-07_17-29-29](https://github.com/user-attachments/assets/c8afc979-d855-4a4d-bd44-b2008048fac7)

Below is a full view of my custom .wad and textures.  
![Screenshot 2024-12-07 173931](https://github.com/user-attachments/assets/7f70e92d-ac50-4738-b46d-338f06858f19)


# Lighting
Similar to what I did for dmPrisonBreak, I used fluorescent lights as the main source of light in the map. The buzzing of the light objects in the level contributed to the oppressive, artificial atmosphere in the prison, and I used plenty of flickering lights to draw attention to certain places of interest in the cells. Exit signs with emissive textures also helped signpost players towards their next goal.  
The main example of this is in the starting sequence of the first level as the player tries to find a way out of the prison block. Turning into a side wing, they find a broken catwalk illuminated with a hanging flickering light. Once they go up the broken catwalk, they can turn around and find the next jump across illuminated by the same light.  
![lighting0](https://github.com/user-attachments/assets/5d767c92-0af6-48c3-b9ba-9886ee8f864e)

Flood lights are used to mark the arrival of Enforcers. Once the lockdown is lifted in the cell block, the once dark block centre is now filled with white light, helping the player make their way out for a new fight.

It was difficult trying to balance so many lights and still give a dilapidated atmosphere to the level. Some places, like the side wing work very well, but I found it slightly difficult how to balance elements of the main prison wing. 