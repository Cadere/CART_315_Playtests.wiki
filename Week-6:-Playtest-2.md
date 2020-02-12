# Playtest: Not Much is working, but you may throw pucks
The initial plan for this playtest was to implement a mechanic where the player character can throw platforms, which stick to the second surface they collide with, and which would allow the player to climb. I quickly ran into issues with the colliders and gravity behavior and was not able to implement any of the platforming aspects. The issues turned out to be caused by using a probuilder object rather than a regular gameobject. Replacing the platforms with a regular gameobject fixed the gravity and collision issues, but I did not have time to implement anything else than the throwing mechanic, with none of its intended consequences.

This prototype thus consisted of a large room with pillars and high platforms and a shallow trench in the center. The camera is in the first person, and the player character can use right click to throw puck-like disks which collide with, but do not influence other objects except themselves.

My design questions had to be changed at the last minute since I was not able to get most of my planned mechanics working.
## Questions
