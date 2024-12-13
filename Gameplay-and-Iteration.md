My main goal for the first level of Atlas Prison was to create content-dense environments and use enemy ambushes to keep players alert and on the move.
The entire first area uses Zombie enemies to keep the player moving, chucking projectiles Zombies also can't be killed with the starting shotgun, meaning players can't treat this as a combat encounter. 

# v1.0 and Final Map Walkthrough
[![_thumbnail1](https://github.com/user-attachments/assets/2af80a60-e914-4059-8be6-18adcf22e511)](https://youtu.be/oNqfMgUGKaw)


# v0.3
As I fleshed out the geometry of my stage, I needed to make sure the fence textures on catwalk floors and railings rendered correctly, marking them as `func_detail_illusionary` and adding a `clip` brush to them for collision. This made fights on the catwalks more interesting, with hitscan weapons able to pass through and hit targets on the other side of them, but still blocking movement and projectiles. 

Other geometry updated included doors, as I needed a standard size figured out for a new texture as I was still using a placeholder texture for them. In the end, I settled on two sizes of door, a 64x96 side-opening door and a 96x96 vertically-opening shutter. This standard was replicated throughout the map.  
Other details included making sure each cell had a light strip, even if it didn't have a light object. Consoles were added to security stations, and various pipes and junction boxes added as decoration, adding a sense of functionality to the location. Textured crates and shields were also added to provide some flavour to the cover available to players. I also created a broken prison bars prefab, allowing Zombies to chuck projectiles at the player but prevent them from to chasing them.

I tried adding a more dramatic flair to certain encounters, such when the player lifts the lockdown in the cell block, illuminating the once-dark area with floodlights for the arrival of the incoming Enforcers.

# v0.2
During my development process I found myself dealing with the limits of _Quake_'s engine, but also finding out how to better adjust my design process to fit it. I found it good to use the 'Ambush' flag on enemies, meaning they won't engage the player unless they are personally provoked. I could stagger combat encounters to create more consistent friction as the player moved through the level, instead of a single large encounter that would remove all challenge further down the line.

![Screenshot 2024-12-07 155817](https://github.com/user-attachments/assets/16786272-1c02-41c3-8e5a-ce976582be57)

The prison cells make for ideal ambush points for the player as the Zombies will stay dormant until the player walks by, usually blocking the way the player came to keep them moving forward.

![Screenshot 2024-12-07 155841](https://github.com/user-attachments/assets/6980c34e-0222-4cf1-8dc8-e9280b8f64b8)

This Grunt enemy is dormant as the player comes down the stairs, as a more impactful way to replenish the player's shotgun shells instead of giving them an ammo pickup. Players feel good about being able to get the drop on an oblivious character they can kill. It is a one-off as not to make it boring or stale, and the player gets plenty of legitimate combat encounters with Grunts later on to prove themselves.


As part of increasing the density of content in the starting room, I made sure certain enemies only spawned when the player had gone past a certain area to ensure they wouldn't instantly engage the player all at once. This gave the impression of a more active and alive map, as well as keeping the player on their toes. The final combat encounter in the level has a layered introduction of enemy types to keep the player fresh, having to apply different strategies and weapons on-the-fly.

My thoughts are expanded on further in this video commentary of the first level:
[![_thumbnail](https://github.com/user-attachments/assets/e741abc2-4fff-4b85-a203-a128af170a72)](https://www.youtube.com/watch?v=xa0LPHskKPw)
