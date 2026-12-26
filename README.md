# LaseVoiceMobs

[Download 1.0.0](https://github.com/Tokinnsss/LaseVoiceMobs/releases/tag/v1.0.0) · [Issues](https://github.com/Tokinnsss/LaseVoiceMobs/issues)

Mobs can hear you talk. Speak in Plasmo Voice near monsters and they will come to the sound.

## Features

- Monsters react to voice. Hostile mobs go to the place where they heard you. If they see a player they attack as usual, if not, they look around and forget.
- Loudness matters. The distance depends on how loud you speak and on the voice distance chosen in Plasmo Voice. Quiet speech is heard only a few blocks away, shouting up to 32.
- Walls and sneaking. Voice is heard at 60% of the distance through walls and at half the distance while sneaking.
- Sculk hears too. Sculk sensors, shriekers and the Warden react to voice that carries 9 blocks or more. A few seconds of shouting nearby make the Warden angry.
- Fair exceptions. Endermen, piglins, hoglins, guardians and several other mobs ignore voice. The list is in the config.
- Live meter. Admins can see their loudness, hearing distance and the number of mobs on the way.
- Fine tuning. Sensitivity, distance, speed, number of mobs and disabled worlds are set in the config.

## Commands

- `/voicemobs test` — show your loudness and how far mobs hear you, run again to turn off
- `/voicemobs reload` — reload config.yml
Permissions: lasevoicemobs.admin (operators).

## Notes

- Players in creative or spectator mode and vanished players are not heard.
- There is no voice chat on Bedrock, so Bedrock players do not attract mobs.

## Requirements

- Paper or Purpur 26.3, tested on Purpur 26.3
- Java 25+
- Plasmo Voice 2.2.1 (required on the server, and the mod for players who want to talk)

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `LaseVoiceMobs-1.0.0.jar`

## Gallery

![LaseVoiceMobs 1](gallery/1.jpg)

![LaseVoiceMobs 2](gallery/2.jpg)

## License

All Rights Reserved.
