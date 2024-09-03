Tutorial #1: Adding New Trainer Sprites

1. Create a new directory in graphics called trainer_sprites and add the following grit flags by making a gritflags.txt file to the folder:
-gzl -gB4 -fts -fh -pe16 -pzlz77 -gu8

![image](https://github.com/user-attachments/assets/acf0f5ae-b070-4786-8f36-6f3f40d174cc)

2. Get your new Trainer sprite and index it to 16 colours. When that's done, place it in the new directory. Make sure there's no whitespace in the file name!

![image](https://github.com/user-attachments/assets/342c7493-91ed-4536-9d17-17a1a24d4f15)
![image](https://github.com/user-attachments/assets/81a123f2-6a59-4f21-b0de-125067766a13)

3. Get the number of the Trainer sprite you want to replace. Trainer editors (like G3T's or Hopeless Trainer Editor's) can show you this quite easily.

![image](https://github.com/user-attachments/assets/e17ca0b9-3799-445f-8ecf-77d3e5e309a3)

4. Calculate the offset in the Trainer sprite table of this new sprite. The Trainer sprite table by default is at 0x823957C. To get the correct offset, multiply the Trainer sprite id by 8, and add it to the table offset. So for above: 106 * 8 + 0x823957C = 0x82398CC. 
5. Calculate the offset in the Trainer palette table of this new sprite. The Trainer palette table by default is at 0x8239A1C. To get the correct offset, multiply the Trainer sprite id by 8, and add it to the table offset. So for above: 106 * 8 + 0x8239A1C = 0x8239D6C
6. Add these new offsets to the bottom of the repoints file found in the main directory. The labels should be [FILE_NAME]Tiles for the calculate sprite table offset, and [FILE_NAME]Pal for the calculated palette table offset:

![image](https://github.com/user-attachments/assets/ddbf9022-c170-4eba-b524-7c467bd83bd0)

7. Now compile, and then your new sprite should show up in-game! Whenever you need to make changes to the sprite, simply edit the file and recompile. No need to worry about editing the repoints file again and messing with the offsets.

![image](https://github.com/user-attachments/assets/1edd326d-a7f8-47c6-86d8-8ca2ccece25e)
