Basic Music Insertion
Requirements: 
- The ID of the song you want to replace
- A midi formatted to use a vanilla or custom voicegroup. If custom, the voicegroup has to be added via Sappy or a hex editor.
Step 1: Place your midi in the audio/sounds folder.
Step 2: Create a text file with the same name as your midi + flags at the end. For example, if my midi was called mus_dp_vs_wild.mid, my text file would be called mus_dp_vs_wild_flags.txt.
Step 3: Open the flags file you just created, and add this:
-V VOLUME -G 0xOFFSET

Step 4: Change the volume to a number from 0-127. I believe overworld songs use 80, and battle songs use 90.
Step 5: Change 0xOFFSET to the offset of the voicegroup.
Step 6: Open songs (in CFRU's root folder), and add this at the bottom:
SONG_ID midi_name_without_extension

Step 7: Change SONG_ID to the one you want to replace, and midi_name_without_extension to the midi's name without the extension.
Step 8: Compile the CFRU and it should all work!
Quick example:
My mid is called mus_hg_vs_gym_leader.
Flags is called mus_hg_vs_gym_leader_flags.
Inside of flags is this:
-V 127 -G 0x9312A60

It means it'll play the song at volume 127 (max), and using voicegroup 0x1312A60.
My songs file looks like this:
365 mus_hg_vs_gym_leader
Which means it'll replace song 365 (not in vanilla, but an unused song in my rom)