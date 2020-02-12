# Playtest: Not Much is working, but you may throw pucks
The initial plan for this playtest was to implement a mechanic where the player character can throw platforms, which stick to the second surface they collide with, and which would allow the player to climb. I quickly ran into issues with the colliders and gravity behavior and was not able to implement any of the platforming aspects. The issues turned out to be caused by using a probuilder object rather than a regular gameobject. Replacing the platforms with a regular gameobject fixed the gravity and collision issues, but I did not have time to implement anything else than the throwing mechanic, with none of its intended consequences.

This prototype thus consisted of a large room with pillars and high platforms and a shallow trench in the center. The camera is in the first person, and the player character can use right click to throw puck-like disks which collide with, but do not influence other objects except themselves. Due to physics quirks, the pucks stop moving very slowly and keep fluttering about and colliding with eachother for a long while.

My survey questions had to be changed at the last minute since I was not able to get most of my planned mechanics working. The initial design question was intended to observe how ricocheting platforms would enable players to exercise their understanding of throwing and physics and how they would enable players to explore the environment. Since the main features were not functional, I did not have specific design questions for this version of the prototype and decided to simply observe how players approached throwing pucks. Most of my information relies on comments the players offered of their own volition.

## Questions
* How do you feel about the size of the pucks?
* How do you feel about the speed of the throw?

## Tests
### Playtest 1
* At this point, the throw function was not fully functional and would only throw in one direction, regarless of camera. Comments thus reflect this.
* This player felt like the infinite movement of the puck after it is thrown added to the experience and brought them a feeling that they'd brought something alive in the world.
* This player liked the environment, as they felt its size left plenty of space and interesting obstacles for the pucks to encounter. They found the environment was visually interesting and entertaining to explore.
* Unsurprisingly, this player felt that it would have been better if the pucks were shot according to the camera view.
* This player felt that a noise upon puck throwing and puck landing would have significantly added to the experience.

### Playtest 2
* By this playtest, I had managed to modify the puck firing script so that it fired in the direction of the camera.
* This player's first comment was "I have no idea what I'm shooting but it's fun".
* This player loved the environment: they felt it was visually interesting, that the textures and size of the room were appropriate.
* This player appreciated the continued movement of the pucks. They expressed enthusiasm upon realising that pucks did not despawn, and enjoyed the perspective of filling the space with pucks. 
* This player criticized the absence of clear goal or obvious interactions between the world and the pucks.
* This player felt like throw speed and general physics behavior were appropriate.

### Playtest 3
* This player felt enthusiastic about the throwing action and felt it differed from previous mechanics which simply place the object in the space. 
* This player enjoyed the physics of the puck's movement, especially that the throw is balistic and not in a flat line. The speed of the throw felt appropriate to them. 
* This player also appreciated the perpetual movement of the pucks. 
* This player attempted to climb on the pucks, but deplored the fact that they were difficult to step on because the player character collides with them and kicks them around.
* This player appreciated the environment, especially the use of textures. 
* This player also appreciated the puck's texture especially.

### Playtest 4
* This player was more adventurous with puck uses, intentionally attempting to have the pucks interact with them and the environment. 
* This player threw pucks at pillars and platforms, commenting that they liked how they were able to get the pucks to ricochet. 
* This player threw pucks down under themselves, jumping up on the pucks to allow themselves to jump much higher and reach higher places, but was not able to use this to get on the higher platforms.
* This player noticed a bug in which the puck throwing is only visible in some directions.
* When asked about their feeling on the size and speed of the pucks, the player commented that they felt like a big freesbie. They felt the speed was interesting in that it allowed the player to track the object but gave them an expectation that the puck would hurt to receive: the size and speed of the puck made this player feel like it would be capable of damage. They especially like the speed of the richochets.

## Comments
While this prototype did not contain the main mechanic I initially meant to test, which was the ricocheting platforms, it was nonetheless useful. All players in this playtest round appreciated the environment and the use of textures and felt like the environment was appropriate for a throwing action. The throwing action and the speed at which the pucks moved, as well as how physics affected them, was appreciated. This playtest made it obvious that the pucks will need to be or become larger, as well as be more stable, for the players to consider them as potential platforms. The puck speed, however, does not need to be modified. 