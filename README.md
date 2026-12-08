# Fuck Phantom Strike

This item can go fuck itself.

![Vindicta](images/vindicta_speech_bubble.png)

**Please don't use this in-game.**

# Overview

This program does three simple things:

1. It opens the *Deadlock* log file for reading (with the `-condebug` and `+snd_showstart 1` option);
2. It waits until it sees the line `sounds\mods\armor\phantom_strike\phantom_strike_cast_01.vsnd`.
3. When it sees that line, it will send a parry key press to the game window.

# Usage

1. Launch *Deadlock* with the `-condebug` and `+snd_showstart 1` options.
2. Launch this program.
3. Bind your parry key to `F`.

# Note on Proof of Concept

This program is a proof of concept. Use of this program is not possible in a cheat-disabled (`sv_cheats=0`) server, as the `snd_showstart` convar is disabled. This includes all official game servers (standard, ranked, Street Brawl, etc.).

# Notes

- This project is just for fun. It was created after an abominable experience in a game after a Billy phantom striked  me five (5) consecutive times and punched my guts out.
- This is cheating. Do not use this in game. Actually learn the game and learn how to parry phantom strikes.
- Should this item be removed or nerfed, this repository will subsequently be archived.

## Notes on Parrying Phantom Strikes

- The startup for Phantom Strike (the time before its cast to the time it hits you) is roughly the same as an average human's reaction time. Given that you will be focusing in other things in the game, reaction parrys are highly unlikely.
- You should instead learn to read when a phantom strike is coming. If they have phantom strike and they are staring at you and running at you full speed, they are likely going to phantom strike you. Get ready to parry.
- Unstop should be used like counterspell. Think of it as a parry with an extra long window.