# Tools required:
VS code/ Notpad++ or some tools through which you can search for specific lines.

# Start!
##### Creating a follower image.
First of all, you'll need a 6 framed, transparent, 16 coloured, vertical spritesheet of your follower mon. Something like this:

![wartortle](https://github.com/user-attachments/assets/9514e577-4cf2-42af-8ee9-1bc542405486)

Now we need to rename this image to this format name:
```gFollowerMonPic[Pokemon number]_[Pokemon name]```
For example our wartotle spritesheet is named:
 ```gFollowerMonPic0008_Wartortle.png```
Now put this image into graphics/Follower_Mons folder, here's a look:

![image](https://github.com/user-attachments/assets/b0e3f8eb-4027-4532-9fb4-50c32c4e1aa6)

### 1. In include/follower_mon_sprites.h
goto end of this file, here is a look:

![image](https://github.com/user-attachments/assets/878ab0b9-38e7-4832-bdb9-506ae8856b6d)

In ```image declarations``` we declare our image by using
```extern const u8 [Img name]Tiles[];```
In my case it becomes, 
```extern const u8 gFollowerMonPic0008_WartortleTiles[];```

In ```palette declarations``` we declare our image palette by using
```extern const u16 [IMG name]Pal[];```
In my case it becomes,
```extern const u8 gFollowerMonPic0008_WartortlePal[];```

Here is how it looks now:

![image](https://github.com/user-attachments/assets/6d5ebabc-1dae-4f4e-8f3a-8aa3112f40ce)

### 2. In include/new/character_costumization.h
goto end of this file, following the format there, we add ```extern const u8 gFollowerMonPic0008_WartortlePal[255];```
Here i show so that i don't get questioned:

![image](https://github.com/user-attachments/assets/38e42a8f-a62e-46cd-a521-de73ebbd2956)


### 3. In src/character_costumization.c
Find for ```static const struct SpritePalette gObjectEventSpritePalettes12[]```
Here is how this should look:

![image](https://github.com/user-attachments/assets/e0be7979-4a80-497a-9ccc-9a6f477924e4)

add an entry for your sprite here declaring it a unique palette id (Following the synatax of adding plus 1 is better)
Following how is it going we declare it like this (before 0x11ff line) ```{gFollowerMonPic0008_WartortlePal, 0x1207},```
Here i show:

![image](https://github.com/user-attachments/assets/31a6ed51-0f33-4b09-a499-e9e682684084)

In the same file we look for ```static NPCPtr sOverworldTable2[]```
Here is how it looks:

![image](https://github.com/user-attachments/assets/a12613eb-2f8c-4cc4-9728-ce799218bb16)

Following the syntax going there we add this ```&gFollowerMonGfxTable0[7],```
And here is now how it looks:

![image](https://github.com/user-attachments/assets/3d619526-d474-4347-bbe3-46a2fa01bb83)

#### NOTE: Don't forget to save these editings!

### 4. In src/tables/follower_mon_sprites.c
At the start of the file you can see this:

![image](https://github.com/user-attachments/assets/2a17019d-1fc2-4847-b949-41348a570bed)

* Just follow the syntax there and add ```MON_OW_TEMPLATE_32x32_FRAMES(0008, Wartortle)``` to the 'add follower frames here'
* Just below it in 'add follower graphics here' we follow the syntax and add ```    MON_OW_OBJECT_GRAPHICS(1207, Wartortle)```
Here is a view how it looks now :

![image](https://github.com/user-attachments/assets/7f5ba031-dfd8-4b9e-8acd-45be8caab518)

* Now, just below it in 'link species with overworld sprites' we follow the syntax and add ```[SPECIES_WARTORTLE] = 0X0107,```
Hit save and FINALLY we've added a new follower pokemon to the project!
* Now use ```python scripts//clean.py ALL``` and then ```python scripts//make.py```
* Get the added pokemon, switch it as the first pokemon, talk to Pallet town Fat Guy and see the magic
* You can ask me for follower sprites upto gen8 (I have them converted for the CFRU expansion project)
THANKS AND REGARDS!
