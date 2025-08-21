
Ah so testing mugshots with my CFRU, I found out that they still work if you have TUTORIAL_BATTLES defined:
```
.equ VAR_PRE_BATTLE_MUGSHOT_STYLE, 0x503A
.equ VAR_PRE_BATTLE_MUGSHOT_SPRITE, 0x503B

.global Mugshot_script

Mugshot_script:
    msgbox BattleMe 0x6
    setvar 0x8000 0xfefe
    setvar VAR_PRE_BATTLE_MUGSHOT_STYLE 0x2
    setvar VAR_PRE_BATTLE_MUGSHOT_SPRITE 0x0
    trainerbattle3 0x3 0x146 0x100 LossMessage
    end
```
Just changes are: You need to use trainerbattle3 macro and the var 0x8000 should be set 0xFEFE
This is the script invis made for HMA (You can use as a test)
```
section0: # BFAAC0
  lock
  faceplayer
  setvar 0x8000 0xFEFE
  trainerbattle 03 Franklin 0x100 auto
  release
  end
```

<img width="240" height="160" alt="image" src="https://github.com/user-attachments/assets/a4706366-9503-4c0e-b59d-a29b1d338100" />

