1. Create a new directory in graphics called Overworlds inside your CFRU-expansion repo. Now makes a .txt document named gritflags.txt and place this inside this:
 -gB4 -fts -fh -gu8


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a2caa5e0-a98c-472e-93c7-de01d628e50a" />

2. Get your new overworld sprite sheet and index it to 16 colours. The sheet should contain all frames for the sprite, stacked vertically. When that's done, place it in the new directory. Make sure there's no whitespace in the file name!
Note the order of the frames:
1. Look Down
2. Look Up
3. Look Left
4. Walk Down - Left Foot
5. Walk Down - Right Foot
6. Walk Up - Left Foot
7. Walk Up - Right Foot
8. Walk Left - Left Foot
9. Walk Left - Right Foot
10. Vs. Seeker
Here, I'll be using a 16x32 each frame, 9 framed vertical spritesheet.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d3525f68-4bf6-4d64-84ee-e22000702fe9" />

I named it gEventObjectPic_Riley.png

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a41b6dcc-5d0a-4e45-9b39-40982ed83b80" />

3. Create a new file in src/Tables/ called overworld_sprites.c.
<img width="230" height="35" alt="image" src="https://github.com/user-attachments/assets/53926714-1e30-47c0-ab8c-31ee8bdb383d" />

4. Paste the following in it:
```
#include "../defines.h"
#include "../../include/constants/event_objects.h"

#define EVENT_OBJ_PAL_TAG_NONE 0x1102
#define gEventObjectBaseOam_16x16 ((const struct OamData*) 0x83A36F8)
#define gEventObjectBaseOam_16x32 ((const struct OamData*) 0x83A3710)
#define gEventObjectBaseOam_32x32 ((const struct OamData*) 0x83A3718)
#define gEventObjectBaseOam_64x64 ((const struct OamData*) 0x83A3720)
#define gEventObjectSpriteOamTables_16x16 ((const struct SubspriteTable*) 0x83A3748)
#define gEventObjectSpriteOamTables_16x32 ((const struct SubspriteTable*) 0x83A379C)
#define gEventObjectSpriteOamTables_32x32 ((const struct SubspriteTable*) 0x83A37F0)
#define gEventObjectSpriteOamTables_64x64 ((const struct SubspriteTable*) 0x83A38D0)
#define gEventObjectImageAnimTable_PlayerNormal ((const union AnimCmd* const*) 0x83A3470)
#define gEventObjectImageAnimTable_Standard ((const union AnimCmd* const*) 0x83A3368)
#define gEventObjectImageAnimTable_Surfing ((const union AnimCmd* const*) 0x83A3584)
#define gEventObjectImageAnimTable_FieldMove ((const union AnimCmd* const*) 0x83A3638)
#define gEventObjectImageAnimTable_Fishing ((const union AnimCmd* const*) 0x83A3668)
#define gEventObjectImageAnimTable_VsSeekerBike ((const union AnimCmd* const*) 0x83A3640)
```

Now, for your overworld sprite, add the line extern const u8 [YOUR_FILE_NAME]Tiles[];
Note that this image does not include some of the defines listed above. They are still required. 
<img width="476" height="79" alt="image" src="https://github.com/user-attachments/assets/7bcfd8e6-bdd6-44d4-9bdf-9b54cee5c257" />

5. Add a table with the following structure to your file. Note that each entry in the table corresponds to a different frame Id. If you add more (or less) frames, change the amount of entries in the table. By default, this example can be used for standard Trainers.
```
static const struct SpriteFrameImage gEventObjectPicTable_[CUSTOM_SPRITE_NAME][] =
{
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 0),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 1),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 2),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 3),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 4),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 5),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 6),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 7),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 8),
    overworld_frame([YOUR_FILE_NAME]Tiles, IMAGE_WIDTH / 4, IMAGE_HEIGHT / 4, 9),
};
```

For my 16x32 Example, it will be:
```
const struct SpriteFrameImage gEventObjectPicTable_Riley[] =
{
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 0),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 1),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 2),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 3),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 4),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 5),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 6),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 7),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 8),
    overworld_frame(gEventObjectPic_RileyTiles, 2, 4, 9),
};
```
Remember, 2 is for 16 size while 4 is for 32 size.

Overall look:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bba36d3d-c358-41f0-99c7-22b3420b8a67" />


6. Add a table with the following structure to the file:
```
const struct EventObjectGraphicsInfo gEventObjectGraphicsInfo_[CUSTOM_SPRITE_NAME] =
{
    .tileTag = 0xFFFF,
    .paletteTag1 = 0x[OW_SPRITE_PALETTE_NUMBER],
    .paletteTag2 = EVENT_OBJ_PAL_TAG_NONE,
    .size = ([WIDTH] * [HEIGHT]) / 2,
    .width = [WIDTH],
    .height = [HEIGHT],
    .shadowSize = SHADOW_SIZE_M, //Can also be SHADOW_SIZE_S, SHADOW_SIZE_L, or SHADOW_SIZE_XL
    .inanimate = FALSE,
    .disableReflectionPaletteLoad = FALSE,
    .tracks = TRACKS_FOOT, //Can also be TRACKS_TIRE
    .gender = MALE, //Can also be FEMALE
    .oam = gEventObjectBaseOam[WIDTH]x[HEIGHT],
    .subspriteTables = gEventObjectSpriteOamTables[WIDTH]x[HEIGHT],
    .anims = gEventObjectImageAnimTableStandard,
    .images = gEventObjectPicTable[CUSTOM_SPRITE_NAME],
    .affineAnims = gDummySpriteAffineAnimTable,
};
```
So for my 16x32 Riley it becomes:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f60fbb76-0b5a-45a1-b4c6-88bafecb7667" />


Here is a better look at mine:
```
const struct EventObjectGraphicsInfo gEventObjectGraphicsInfo_Riley =
{
    .tileTag = 0xFFFF,
    .paletteTag1 = 0x2100,
    .paletteTag2 = EVENT_OBJ_PAL_TAG_NONE,
    .size = (16 * 32) / 2,
    .width = 16,
    .height = 32,
    .shadowSize = SHADOW_SIZE_M, //Can also be SHADOW_SIZE_S, SHADOW_SIZE_L, or SHADOW_SIZE_XL
    .inanimate = FALSE,
    .disableReflectionPaletteLoad = FALSE,
    .tracks = TRACKS_FOOT, //Can also be TRACKS_TIRE
    .gender = MALE, //Can also be FEMALE
    .oam = gEventObjectBaseOam_16x32,
    .subspriteTables = gEventObjectSpriteOamTables_16x32,
    .anims = gEventObjectImageAnimTable_Standard,
    .images = gEventObjectPicTable_Riley,
    .affineAnims = gDummySpriteAffineAnimTable,
};
```
Remember, Palette tag 1 is important and will be based on the palette we assign in character_costumization.c in later steps.

7. Now let's Open character_costumization.c in Visual Studio Code (I'm doing that in notepad ++)
Find `sOverworldTable6` and just before #endif add this:
```
extern const struct EventObjectGraphicsInfo gEventObjectGraphicsInfo_[CUSTOM_SPRITE_NAME];
static NPCPtr sOverworldTable7[] =
{
	&gEventObjectGraphicsInfo_[CUSTOM_SPRITE_NAME],
};
``` 

You also need to add gOverworldTable7 to gOverworldTableSwitcher like this:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0efc8d3c-9a5d-4c7a-8341-8397a1a8e26c" />


8. Now we come to the Palette assignment, Just below gObjectEventSpritePalettes20, Paste this
```
extern const u16 gEventObjectPic_[CUSTOM_SPRITE_NAME]Pal[];
	const struct SpritePalette gObjectEventSpritePalettes21[] = {
		{gEventObjectPic_[CUSTOM_SPRITE_NAME]Pal, 0x2100},
	};
```
Also in gObjectEventSpritePalettesSwitcher add
```
		[0x21] = gObjectEventSpritePalettes21,
```

Just so as it becomes like this for me:

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bc2d24b9-635c-4cad-a7c5-5068c989a4e1" />


Amazing, Everything is done! Let's show it as an NPC using advance map. Remember Advance map has many Unkown field, but first Unknown second box is for our table. If it is 0 then sprite is used from overworld table 1. In our case, we need to make it 6 so it uses overworld from table 7. Also note that instead of Picture number being 1, it must be 0 (Same convention, our 1 is 0 there... our 2 will be 1 for it)
Lemme show up now Example.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/45db9a10-7e3b-4e29-9c88-56595889ceda" />


Remember to edit only this Unknown for tables. If the value for Picture number is wrong then there will be undesired results like using overworlds from 1 table before.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7596da0d-37a6-4f35-a135-9f63fdac99f1" />
