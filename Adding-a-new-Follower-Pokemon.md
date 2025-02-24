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

### In include/follower_mon_sprites.h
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

### In include/new/character_costumization.h
goto end of this file, following the format there, we add ```extern const u8 gFollowerMonPic0008_WartortlePal[255];```
Here i show so that i don't get questioned:

![image](https://github.com/user-attachments/assets/38e42a8f-a62e-46cd-a521-de73ebbd2956)


### In